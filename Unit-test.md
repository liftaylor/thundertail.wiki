根据网上查的资料来说，unit test就是用来测试某个程序的function有没有正常工作的。
比如下面这个加法class:


    using System;

    public class original_class
    {
        public int add(int a, int b)
        {
            return a+b;
        }
    }


之后如果用nunit的话，需要另一个测试用的class：

    using System;
    using NUnit.Framework; //nunit

    [TestFixture]
    public class Test_class
    {
       [Test] //开始测试
       public void AddTest()
       {
          var original_class = new original_class(); 
          var result = original_class.add(2,5); //加法class里的function，这里设为2+5
          Assert.AreEqual(7,result);  // 对比运算结果
        }

       [Test] //第二个测试，测试如果结果和正确值不符的情况
       public void False_AddTest()
       {
          var original_class = new original_class(); 
          var result = original_class.add(-5,5);  //result=0 
          Assert.AreEqual(7,result);  //对比7和result的值
       }
    }   



大概就是这样，至于如何在nunit里运行，还没试过