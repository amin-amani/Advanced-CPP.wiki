std::arry is like a regular array

```
std::array<int,5> data;
```

std::vector is an array without limited capacity

```
std::vector<int> data;
```


std::list is a linked list

```
std::list<int> data;
```
iteration example:

```
for(std::list<int>::iterator it=data.begin();it != data.end();it++ )
{
   std::cout<<*it<<std::endl;
}
```

attention iteration like this causes an error because `it < data.end()` is nonsense in list class defenition

```
for(std::list<int>::iterator it=data.begin();it < data.end();it++ )
{
   std::cout<<*it<<std::endl;
}
```