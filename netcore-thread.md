# avait and async net core

using System;
using System.Threading.Tasks;
using System.Collections.Generic;
using System.Linq;
public class Program
{
	public static void Main()
	{
		Console.WriteLine("Hello World");
		int r = DoMultipleAsyncOperations().Result;
		//Thread.Sleep();
		Console.WriteLine("rr"+r);
	}
	
	static async Task<int> DoMultipleAsyncOperations()
{
    // Create a list of tasks
    List<Task<int>> tasks = new List<Task<int>>();

    // Add asynchronous operations to the list
    tasks.Add(Task.Run(async () => await Operation1Async(10000)));
    tasks.Add(Task.Run(async () => await Operation1Async(5000)));
    tasks.Add(Task.Run(async () => await Operation1Async(2000)));

    // Wait for all tasks to complete
    Console.WriteLine("start");
		int[] r = await Task.WhenAll(tasks);
		Console.WriteLine("end");
		//int rr = r.Sum();
		//Console.WriteLine(">>"+rr);
		
	return r.Sum();
    // Perform any follow-up actions here
}
	
	static async Task<int> Operation1Async(int delay)
	{
		Console.WriteLine(delay);
		Task.Delay(delay);
		return delay;
	}
	static async Task<int> Operation2Async()
	{
		Console.WriteLine("o2");
		Task.Delay(7000);
		return 7000;
	}
	static async Task<int> Operation3Async()
	{
		Console.WriteLine("o3");
		Task.Delay(3000);
		return 3000;
	}
	
}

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