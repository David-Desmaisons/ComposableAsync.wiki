Classic Ping pong Example:

 

    public interface IPingPonger
    {
        Task Ping();
    }

    internal class PingPonger : IPingPonger
    {
        public int Count {get;set;}
        public string Name { get; private set; }

        internal IPingPonger Ponger { get; set; }

        public PingPonger(string iName)
        {
            Name = iName;
        }

        public Task Ping()
        {
            Console.WriteLine("{0} Ping from thread {1}",Name, Thread.CurrentThread.ManagedThreadId);
            Count++;
            if (Ponger != null)
                Ponger.Ping();
            return Task.FromResult<object>(null);
        }
    }

    public static Main(string[] args)
    {
       MainAsync().Wait();
    }

    public async Task MainAsync()
    {
      var fact = new ActorFactory(priority: Priority.AboveNormal);

      var One = new PingPonger("Bjorg");
      IPingPonger Actor1 = fact.Build<IPingPonger>(One);

      var Two = new PingPonger("Lendl");
      IPingPonger Actor2 = fact.Build<IPingPonger>(Two);

      One.Ponger = Actor2;
      Two.Ponger = Actor1;

      await Actor1.Ping();
      Thread.Sleep(10000);

      Console.WriteLine(One.Count);
      Console.WriteLine(Two.Count);
    }


Corresponding output:

    Bjorg Ping from thread 10
    Lendl Ping from thread 11
    Bjorg Ping from thread 10
    Lendl Ping from thread 11
    Bjorg Ping from thread 10
    Lendl Ping from thread 11
    .......


