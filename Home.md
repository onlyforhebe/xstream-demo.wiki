Welcome to the xstream-demo wiki!

```
<Items>
  <Item id='item1' description='item with content' type='content'>
    This is content.
  </Item>
  <Item id='item2' description='item with attachment' type='attachment'>
    <Link>https://onlyforhebe.github.com</Link>
    <Attachment name='a' size='200k'>
      /attachment/a.doc
    </Attachment>
    <Attachment name='b' size='300k'>
      /attachment/b.doc
    </Attachment>
  </Item>
</Items>
```

如上面XML所示，Item有两种形式，一种是包含attribute和value的，另外一种是包含attribute和children的。

如果是只有前者，添加@XStreamConverter(value=ToAttributedValueConverter.class,strings={"text"})在class上方即可解决，但上述情况就无法满足了。此时我们需要自定义Converter去解析这种相对复杂的XML，从而满足实际需求。
    
关键步骤如下：

1、创建自定义Converter，实现Converter接口；

2、重写canConvert方法，return type.equals(Item.class)；

3、解析XML需要重写unmarshal方法。下面是几个关键方法：
```
reader.getAttribute("tag_name")//获取属性值
reader.getValue()//获取tag之间的值
reader.hasMoreChildren()//判断是否有Children
reader.moveDown()//进入Children Tag
reader.moveUp()//返回Parent Tag
reader.getAttributeCount()//返回属性个数
```

利用上述的几个方法，应该能够满足大部分的情况了。

4、注册Converter

```
XStream xstream = new XStream();
xstream.registerConverter(new ItemConverter());
```

5、使Annotation生效

`xstream.processAnnotations(Items.class);`

6、最后转换XML

`Items items = (Items)xstream.fromXML(xml);`

具体实现可参考项目源码。