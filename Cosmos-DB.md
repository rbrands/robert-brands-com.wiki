Everything is stored in a Cosmos DB (NoSQL DB), that has been proven as the most easiest, state-of-the-art and fastest approach not only for developing but also for performance.

For a small web-site as this one the new [Free Tier](https://docs.microsoft.com/en-us/azure/cosmos-db/optimize-dev-test#azure-cosmos-db-free-tier) of Cosmos DB should be good enough.

Create a Comos DB and a container with partition key "/partitionKey". For partitioning see [Partitioning in Azure Cosmos DB](https://docs.microsoft.com/en-us/azure/cosmos-db/partitioning-overview) for an overview. For this site all JSON-objects with the same type have the same partition. This approach optimizes read access without spreading the objects over man partitions causing man RUs.

Access to Cosmos DB is provided by repository class [CosmosDBRepository](https://github.com/rbrands/robert-brands-com/blob/master/Repositories/CosmosDBRepository.cs) that uses [Cosmos DB SDK v3](https://azure.microsoft.com/en-us/blog/new-for-developers-azure-cosmos-db-net-sdk-v3-now-available/) 