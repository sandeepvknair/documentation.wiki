Sample Design

title Enterprise GET /search/supplier


participant "Web page" as w
participantgroup #lightgreen REST API Enterprise
participant server.go
participant search.go
end

participant GRPC API


w->server.go:GET /search/supplier : searchSupplier()


search.go<-server.go:(cmd/server.go->internal\service\search.go)
activate search.go
search.go->GRPC API:RPC searchSupplier
search.go<-GRPC API:Protobuf - [Supplier]

alt #cyan Zero results
search.go<-search.go:Check Number of results = zero
server.go<-search.go:Raise Error
w<-server.go:HTTP 4XX - Error Desc
end
server.go<-search.go:Search Result

deactivate search.go
w<-server.go:JSON : [Supplier]