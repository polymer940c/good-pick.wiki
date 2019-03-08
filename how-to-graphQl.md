[how does schema and Mutation, Query connect?](https://github.com/polymer940c/good-pick/wiki/Set-up-grapgql)  

1. add what you need in the `schema.graphql` file   
2. Add Mutation/Query  
3. Back to the frontend, use Query/Mutation components to call the GraphQL query/mutation   


```
type Query {
  item(where: ItemWhereUniqueInput!): Item
}
```
whoa dude what is `ItemWhereUniqueInput`?   
`ItemWhereUniqueInput` is an object where it looks like this `{id:"123myID456"}`  
the `: Item` is what this query would return   