```golang
// create an implicit client
client := gomo.NewClient(
	gomo.NewImplicitCredentials(
		os.Getenv("CLIENT_ID"),
	),
)

// handle authentication error
if err := client.Authenticate(); err != nil {
	log.Fatal(err)
}

products := []YourProductStruct{}
wrapper, err := client.Get("products", &products)

// handle client request error
if err != nil {
	log.Fatal(err)
}

log.Println("Status Code:", wrapper.StatusCode)
log.Println("Resource Count:", len(products))
```