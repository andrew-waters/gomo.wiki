By default, the `gomo.Client` has a log func that uses the stdlib `log.Println(...)`

You can also use your own logging instrumentation by passing in a function to handle logging:

```golang

handler := func(client *gomo.Client, msg interface{}) {
client.CustomLogger(handler)

client.Log("Your message")
```