# Connect to a Mongo Replica Set
## Mongo Shell
```
$ mongo mongo "mongodb://user:password@localhost/?replicaSet=replset&authSource=admin&maxPoolSize=5"
```

## Connect Using URI
```
	uri := "mongodb://user:password@localhost/?replicaSet=replset&authSource=admin&maxPoolSize=5"
	client, err := mongo.Connect(context.TODO(), options.Client().ApplyURI(uri))
	if err != nil {
		fmt.Println(err.Error())
	}
```

## Connect Using Options
```
	opts := options.Client()
	opts.SetHosts([]string{"localhost:27017"})
	auth := options.Credential{Username: "user", Password: "password", AuthSource: "admin"}
	opts.SetAuth(auth)
	opts.SetReplicaSet("replset")
	opts.SetMaxPoolSize(5)
	client, err := mongo.Connect(context.TODO(), opts)
	if err != nil {
		fmt.Println(err.Error())
	}
```
