Welcome to the aims wiki!

Aims 是基于 akka-http 构建的一个高性能 Restful 风格的微服务框架。

#为什么不直接使用 akka-http ?

akka-http 是从 spray 迁移过来，不管是现在的 akka-http 还是之前的 spray 都是非常了不起的 RESTful 框架。我们可以非常灵活地使用它们写出任意的 http 接口。正因为它的灵活让它可以做很多事情！

但是，当我们需要一个真正的微服务框架时，akka-http 和 spray 需要我们做的事情太多了。我们真正要关注的是如何实现好一个服务，而不是重复地做框架需要处理的事情。例如：GET, PUT, DELETE, POST 请求的映射。

Aims 真正地实现了只让业务开发人员关注如何实现业务。使用它能很快速地实现一个 CURD 的服务，并且你能根据自己的情况使用读写分离的模式。
