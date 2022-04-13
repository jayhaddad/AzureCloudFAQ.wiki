If there's a need to add a new performance counter to Azure Monitor, follow the guidance here: https://docs.microsoft.com/en-us/azure/azure-monitor/agents/data-sources-performance-counters

Things to watch out for:

1. V2 Performance Counters are not supported
2. You have to manually type in your performance counter and you need to make sure you use the right syntax.  Different monitoring agents use different syntax.  For the MMA Agent, you will need to use a syntax such as: GPU Engine(*)\Running Time
3. To verify the performance counter is being captured, run the following KQL query in your workspace: 

```
Perf 
| distinct ObjectName, CounterName
```