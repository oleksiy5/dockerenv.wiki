# Task 

In C#, you can use the Task class from the `System.Threading`. Tasks namespace to run parallel tasks and avoid overriding.

You can create a new task for each instance of the method and start them all at once using the `Task.Run()` method. The Task class also has a non-blocking `WaitAll()` method that can be used to wait for all tasks to complete.

You could also use the `Parallel` class from System.Threading `to run multiple tasks in parallel`. The `Parallel.Invoke()` method allows you to execute multiple tasks at the same time and the `Parallel.ForEach()` method allows you to execute a method for each item of an enumerable collection in parallel.

It's also possible to use the `async/await` pattern to run multiple asynchronous tasks concurrently, but be aware that this pattern is not always the best choice for parallel processing.

> Exercise: 
The following method

# example without task

# example overriding

# improve to overriding

# avait and async net core

public int GetResult()
 46         {
 47 
 48             
 49             int[] data = {1,2,3,4,5};
 50             int[] r = new int[data.Length];
 51             Parallel.For(0, data.Length, i =>
 52                             {
 53                                r[i] = Mod2(data[i],"t"+data[i]);
 54                             });     
 55             // Create a list of tasks
 56             /*
 57             var tasks = new List<Task<int>>();
 58             for(int i=0;i<data.Length;i++)
 59             {
 60                     r[i] = Mod2(data[i],"t"+data[i]);
 61             }
 62 */
 63             return r.Sum();
 64         }
 65         
 66         public int Mod2(int i, string log)
 67         {
 68            int mod = i % 2;
 69            int sleep = (3000);
 70            
 71            Console.WriteLine(log+";time"+sleep+";result "+mod);
 72 
 73            Thread.Sleep(sleep);
 74            //Task.Delay(sleep);
 75            
 76            return mod;
 77         }  






Create two N task (1 to 10 random). 
This task should compute modulo (%) form given number. One return this number to main task which add this number and return to main task. 
Both task should have random delay.