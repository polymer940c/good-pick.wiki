
1. add what you need in the `schema.graphql` file   




```
type Query {
  item(where: ItemWhereUniqueInput!): Item
}
```
whoa dude what is `ItemWhereUniqueInput`?   
`ItemWhereUniqueInput` is an object where it looks like this `{id:"123myID456"}`  
the `: Item` is what this query would return   