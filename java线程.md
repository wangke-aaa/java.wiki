``Welcome to the java wiki!weuiro

java线程
概述

相关关系：
程序：可理解为一组静态代码。
进程：正在进行的程序(静态的代码，运行起来)。
线程：正在执行程序中的小单元。
线程：
1、主线程 ：系统线程

2、用户线程 ：main

3、守护线程（精灵）：比如GC（垃圾回收）
复制代码
线程状态：
1、创建线程（new）

2、就绪状态(start())

3、执行状态(CPU分配run)

4、等待/挂起(wait)

5、-----异常/死亡(exception over)/（或重新回到就绪状态）(notify/notifyAll--唤醒)
复制代码

基本操作
一 、创建线程
方式一：继承Thread类
   1、 定义继承Thread;
  
   2、复写Thread类中的run方法;（目的：将自定义代码存储在run方法中，让线程运行（同时运行，抢夺资源））
  
   3、调用线程的start方法；（目的：启动线程，调用run方法）
复制代码
方式二：实现Runnable接口
  1、定义类实现Runnable接口；
  
  2、覆盖Runnable接口中的run方法；
  
  3、通过Thread类建立线程对象；
  
  4、将Runnable接口的子类对象作为实际参数传递给Thread类的构造方法；
  
  5、调用Thread类的start方法，开启线程并调节Runnable接口子类的run方法；
复制代码
实现方式和继承方式的区别：
继承只能继承一个，具有局限性。
继承Thread: 线程代码存放在子类run。
实现runnable: 线程代码存放在接口的子类run。
应用举例：
方式一：
  //1、继承Thread
      class Test extends Thread{
            private String name;
            Test(String name)
            {
                this.name=name;
            }
            public void run(){     //2、run方法
                for(int x=0;x<60;x++)
                {
                    System.out.println(name+"----"+x);
        
                }
            }
        }
        public class TestMain
        {
            public static void main(String[] args) {
                Test q1=new Test("lisi");
                Test q2=new Test("lisan");
                q1.start(); //3、调用start
                q2.start();
        
            }
        }