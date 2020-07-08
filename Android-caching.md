Caching was implemented using the Room database provider.

The only thing that is cached is the offers request. Whenever we initiate a Get offers request, we save all the offers we receive in the Room database.