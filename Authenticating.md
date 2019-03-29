## Instantiate a client with client credentials

```golang
client := gomo.NewClient(
	gomo.NewClientCredentials(
		os.Getenv("CLIENT_ID"),
		os.Getenv("CLIENT_SECRET"),
	),
)
if err := client.Authenticate(); err != nil {
	log.Fatal(err)
}
```

## Instantiate a client implicitly

```golang
client := gomo.NewClient(
	gomo.NewImplicitCredentials(
		os.Getenv("CLIENT_ID"),
	),
)
if err := client.Authenticate(); err != nil {
	log.Fatal(err)
}
```