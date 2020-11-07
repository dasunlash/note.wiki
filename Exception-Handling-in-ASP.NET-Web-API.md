**Exception Handling in ASP.NET Web API**

1.HttpResposeException
2.Exception Filters
3.Registering Exception Filters
4.HttpError

`public Product GetProduct(int id)
{
    Product item = repository.Get(id);
    if (item == null)
    {
        throw new HttpResponseException(HttpStatusCode.NotFound);
    }
    return item;
}`