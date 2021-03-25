@[TOC](Json计算思路 JsonRemapping  Json重映射)

**下方含git地址**
代码中含有单元测试用例，作使用参考
# 适用场景

最近接收了一个 消息中心 模块的需求，此模块为消息起到消息中转、筛选，以及对消息按照一定规则进行重新组织（删减订阅方不需要的信息，以减小消息体大小，筛选需要的消息进行转发，迎合订阅方需求重新组织数据的需求）。
综上，根本问题在于解析消息内容，且不依赖具体的数据结构。

# 思路
## 方案1
1.  需要一种树形、有层次结构的数据结构，该结构可以按照路径返回其某一节点的值；
2.  该结构可以根据消息体动态自我扩充，也可以将扩充和解析分开，根据消息体的模板扩充，完整的结构可以解析消息体；

## 方案2
1. 利用Jobject 直接解析,相比方案1性能上可能略差（内部有拆装箱操作），但几乎不用关心格式异常问题，以及各种不常用的json标准格式（比如单引号标识key是合法的，单编码时可能考虑不到），老实说再写一遍也难比这个性能高很多；
2. 需要设计映射的数据结构；



# 实现
**方案1** 仍在实现当中，确定了分为节点，叶子节点，数组节点 三种结构，根据消息动态扩充内容，当前节点根据终结符类型，判定在节点后添加兄弟节点或者子节点，因为没有实现完整，这里仅提出构想，不分享这部分代码了

**方案2** 因为不用关心json的解析问题，实现起来较为简单

一般的时候我们只需要这个作为映射的数据结构，路径用特定的符号分隔层级，一层层去找

```java
    [Serializable]
    public class JsonMappingTerm
    {
        public string Source { get; set; }
        public string Target { get; set; }
    }
```
可是会有这种情况
```json
{
	"ID": "001",
	"Name": "test",
	"Mark": "Hello Word",
	"test": "{\"ID\":\"001\",\"Name\":\"test\",\"Mark\":\"Hello Word\"}"
}
```
当然这并不妨碍我们一级一级的向下找，但是在重复读取test内部的数据时会进行反复的序列化、反序列化，或者将反序列化后的内容缓存是一种解决方案，但这似乎并不合理

于是引入了**上下文**概念，MappingTerms 仅充当字段映射，不含分隔符

```java

    /// <summary>
    /// 映射上下文
    /// </summary>
    /// <remarks>
    /// 为解决json中存在的序列化为string的对象的反序列化问题，以及数组的操作差异问题
    /// 引入上下文概念
    /// </remarks>
    [Serializable]
    public class MappingContext
    {
        /// <summary>
        /// source路径
        /// .为分隔符
        /// 后缀为Mappingsymbol，以便实现特定操作
        /// </summary>
        public string SLocation { get; set; }
        /// <summary>
        /// target路径
        /// .为分隔符
        /// 后缀为Mappingsymbol，以便实现特定操作
        /// </summary>
        public string TLocation { get; set; }


        /// <summary>
        /// 具体的映射项
        /// .为分隔符
        /// </summary>
        public List<JsonMappingTerm> MappingTerms { get; set; }
        /// <summary>
        /// 子级上下文
        /// </summary>
        public List<MappingContext> Context { get; set; }
    }
   public class MappingSymbol
    {
        /// <summary>
        /// 数组标识
        /// </summary>
        public static string ARR { get; set; } = "[]";
        /// <summary>
        /// 以Json的方式储存在对象当中
        /// </summary>
        public static string ToJson { get; set; } = "{}";
        public const char Separator = '.';
    }
   ```
有了上下文信息和控制符，就可以相对自由和清晰的处理数据的转换问题了
实现过程中主要的问题是**抽离控制层**，在路径当中的控制字符要单独识别，根据控制字符进入不通的流程处理，下面是主要的代码逻辑，基础操作代码贴出来显得臃肿，**有需要可以Git自取[^1]**



```java
    /// <summary>
    /// json转换器
    /// </summary>
    /// <remarks>
    /// ContextHandle
    /// 1.查找源位置     提供源json的访问
    /// 2. 根据控制符实例化相应的JsonHelper进行操作
    /// 
    /// mappingSymbol是控制符
    /// 
    /// Jsonhelper  提供对json的操作   具体操作需要分jobject，jarr
    /// 包括：
    /// 1.根据context进行赋值操作
    /// 2.构建目标路径   检测、构建目标
    /// 
    /// </remarks>
    public class ContextHandle
    {
        private int MaxRank { get; set; } = 20;
        private IJHelper jsonHelper = null;
         
        public string GetJson(string msg, List<MappingContext> contexts)
        {
            if (string.IsNullOrEmpty(msg) || contexts == null) return string.Empty;


            JToken container = JToken.Parse(msg);
            JObject target = new JObject();
            foreach (MappingContext item in contexts)
                PerfTarget(container, target, item);
            return target.ToString();
        }

        public void PerfTarget(JToken container, JToken target, MappingContext context)
        {
            if (MaxRank-- < 0)
                throw new TeldException(NCExceptionCode.Overflow, $"超出限定最高层级");

            if (container == null || target == null || context == null) return;



            string sLocation;
            if (!string.IsNullOrEmpty(context.SLocation) && context.SLocation.EndsWith(MappingSymbol.ARR))
            {
                sLocation = context.SLocation.Substring(0, context.SLocation.Length - 2);
                jsonHelper = new JArrHelper();
            }
            else if (!string.IsNullOrEmpty(context.SLocation) && context.SLocation.EndsWith(MappingSymbol.ToJson))
            {
                sLocation = context.SLocation.Substring(0, context.SLocation.Length - 2);
                jsonHelper = new JObjHelper();
            }
            else
            {
                sLocation = context.SLocation;
                jsonHelper = new JsonHelper();
            }


            JToken currentContainer = jsonHelper.GetContent(container, sLocation);
            jsonHelper.BuildJObj(target, context.TLocation);

            JToken currentTarget = jsonHelper.GetLoacation(target, context.TLocation);

            jsonHelper.AddData(currentContainer, currentTarget, context.MappingTerms);

            if (context.Context != null && context.Context.Count != 0)
            {
                foreach (MappingContext item in context.Context)
                    PerfTarget(currentContainer, currentTarget, item);
            }

            MaxRank = 20;
        }

    }
```
到这一步已经很明了了，IJhelper 提供了对json的内容查询、路径构建、赋值操作，在不同的实现当中有细微的差别，具体可以查看代码
在此基础上只需要为JsonMappingTerm添加相应的运算控制符， 就可以比较容易的添加聚合、和、差、积、商等数学运算。






[^1]: [Git地址](https://github.com/Hanscang/Repository_ErLiang) ：https://github.com/Hanscang/Repository_ErLiang



