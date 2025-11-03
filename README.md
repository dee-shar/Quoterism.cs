# Quoterism.cs
Web-API for [quoterism.com](https://www.quoterism.com) an website which mission is to provide a vast, inspiring, and carefully curated collection of quotes from influential thinkers, innovators, and visionaries from all walks of life.

## Example
```cs
using QuoterismApi;

namespace Application
{
    internal class Program
    {
        static async Task Main()
        {
            var api = new Quoterism();
            string quote = await api.GetRandomQuote();
            Console.WriteLine(quote);
        }
    }
}
```
