It is possible you may need complete control over the sending and receiving of requests beyond what is provided by the [NodeFetchClient](../blob/master/src/net/nodefetchclient.ts), [SPRequestExecutorClient](../blob/master/src/net/sprequestexecutorclient.ts), or the default [FetchClient](../blob/master/src/net/fetchclient.ts)



export interface HttpClientImpl {
    fetch(url: string, options: any): Promise<Response>;
}