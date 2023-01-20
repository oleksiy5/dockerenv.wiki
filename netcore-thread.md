avait and async net core

     using System;
using System.Threading;
using System.Threading.Tasks;

namespace Run;

public class Example
{
   public static void Main()
   {
      Thread.CurrentThread.Name = "Main";

      var r = new Random();
      int c = r.Next(2,10);



      var l = new List<int>();
      for(int i=1;i<=c;i++)
      {
              //await Task<int>.Factory.StartNew(() => Mod(i));
              //l.Add(Task<int>.Factory.StartNew(() => Mod(i)).Result);
      }

              var com = new Compute();

      Console.WriteLine("result(asyn):" + com.GetResult());
   }

   static int Mod(int i)
   {
           int mod = i % 2;
           int sleep = (1000-(i*100));
           Console.WriteLine("Task"+i+";time"+sleep+";result "+mod);
           Task.Delay(sleep);
           return mod;
   }
}

class Compute
{
        public async Task<int> GetResult()
        {
            Task<int> t1 = Task.Run(() => Mod(2));
            Task<int> t2 = Task.Run(() => Mod(3));
            Task<int>[] tasks = {t1, t2};
            await Task.WhenAll(tasks);
            return t1.Result+t2.Result;
        }
        public int Mod(int i)
        {
           int mod = i % 2;
           int sleep = (1000-(i*100));
           Console.WriteLine("Task"+i+";time"+sleep+";result "+mod);
           Task.Delay(sleep);
           return mod+5;
        }

}




Create two N task (1 to 10 random). 
This task should compute modulo (%) form given number. One return this number to main task which add this number and return to main task. 
Both task should have random delay.