Welcome to the LifeCycleActivity wiki!
  
    因为翻墙还没有成功，看的是一个中国版的安卓官网上介绍和Activity和Fragment。 为什么要去研究生命周期？我带着这个疑问去看，去学习，稍微总结一下。

![](http://blog.csdn.net/hjj0212/article/details/8530273)

    上图中有两个图，关于Activity和Fragment的生命周期的经典图。图也是取自官网上给的。介绍了Activity和Fragment的各种初始方法。看了也去写了一个demo，demo里没什么特别的东西，就是把各个方法用Log 的方式输出，看运行时，切换时，以及各种操作时的执行什么各种方法的调用情况。
    学安卓到现在，刚开始也是像现在这样去写个demo看状态，但是到现在真正用到时候真的好像真没有，也没去考虑。因为我创建一个Activity，就是默认了 创建了一个onCreate（）的方法，然后就在里面引用布局文件。但是，其实看看文档就会明白，其实要让Activity运行起来，首先的有 onCreate（）方法，然后onStart（）方法，onResume（）方法，也就是得有这三个方法都被调用的时候才会显示布局文件的UI，但是我们往往在创建Activity的时候往往也没有刻意的去创建onStart（）和OnResume（），但是UI也是显示出来的，第一：说明了因为继承了Activity基类，所以会自动调用OnStart（）和OnResume()方法，即使我们并没有去创建。第二：因为我不去写也会成功的运行，容易误导了不去考虑生命周期的原因。第三：我该在什么时候去考虑生命周期的这个因素呢？
     我个人了理解时，各个方法除了必须要写的方法（Activity中的onCreate（）和 Fragment的 onCreateView（））外，其他方法在数据交互和数据处理的时候就会显示其作用。因为重写的方法默认的都是super继承父类的方法。 但是如果需要数据交互，就可以在方法中添加一些数据，在各个状态下数据就会很好的交互，所以从这个方面上讲，清晰了解各个Activity中各个状态下执行的方法，就会特别的重要。
     具体我在网上看到了一个小例子深有体会.具体是程序启动时加载一个动画animal,我们一般想的就是在onCreate（） 的方法中去 AnimationDrawable anim = (AnimationDrawable) image.getBackground();  anim.start();  声明并且去调用启动的方法。可是无论如何也只是加载了第一帧，但是如果放在一个button 的事件里就会可以运行，这样的稀奇的事儿可能会让人摸不着头脑，但是把该代码写在 onWindowFocusChanged（）方法的时候，就会正常运行， 最后给出的原因是：程序启动时想要获取视特定视图组件的尺寸大小，在onCreate中可能无法取到，因为窗口Window对象还没创建完成，这个时候我们就需要在onWindowFocusChanged里获取。其实在运行的时候也是调用了onWindowFocusChanged（）的方法，但是只是super基类了onWindowFocusChanged（）方法，这就是我们要重写onWindowFocusChanged（）的原因，不仅是继承基类方法，也要去写我们去写必要的代码。  其实这就说明了理解生命周期是多么重要，不然就不会想着去onWindowFocusChanged（）去初始化animal。
   事实上，其实还有很多时候会用到生命周期以及重写生命周期的方法。我觉得这个很重要，之后会在以后的项目和学习中去总结什么时候重写生命周期方法。
   这几天看了文档就会发现，一个成熟的项目中的Activity和fragment其实是思考和慎重地方会很多。而现在用的还很少，慢慢总结，加油学习吧。另外很感谢飞哥能够带着我们去学习，有人带确实很多问题解决很快，也会有方向（下次不会矫情了，哈哈）。
  
        


