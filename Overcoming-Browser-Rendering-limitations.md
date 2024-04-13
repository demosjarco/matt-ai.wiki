Due to browser rendering's *harsh* limitations, I needed to use a queue for everyone's requests. So I made this "callback" system via web sockets. This runs independently per message, per person on the site at any given time.

```mermaid
sequenceDiagram
    actor user
    participant pagesFunctions
    participant clientServiceWorker
    participant handlerDurableObject
    participant ztDns
    participant queue
    participant worker
    participant browserRendering

    user ->> pagesFunctions: Send message that uses links
    pagesFunctions -) handlerDurableObject: Request + pk + reuse?
    Note over pagesFunctions,handlerDurableObject: If no reuse id, a new ws is established
    handlerDurableObject ->> ztDns: Check if good url
    break if bad url
        ztDns ->> handlerDurableObject: reject
        handlerDurableObject -) pagesFunctions: reject url
        pagesFunctions -x user: Show finished message without url context
    end
    ztDns ->> handlerDurableObject: ok
    par
        handlerDurableObject ->> queue: Request + Handler id
        handlerDurableObject -) pagesFunctions: ws connection
        pagesFunctions ->> clientServiceWorker: Setup in background
    end
    loop every 2 seconds or 100 requests
        queue ->> worker: batch chunk
        Note over queue,worker: Matching BR limits (2 max concurrency)
        loop Each message in queue
            worker ->> browserRendering: Visit page
            browserRendering ->> worker: Page data
            worker -) handlerDurableObject: Page data
        end
    end
    handlerDurableObject -->> clientServiceWorker: Page data
    clientServiceWorker ->> pagesFunctions: Inject as context to message generation
    pagesFunctions -x user: Show finished message
```

# Legend

> [!TIP]
>
> -   Solid lines with solid arrows are internal connections
> -   Solid lines with open arrow are RPC connections
> -   Dotted lines with solid arrows are web socket connection

`DO`
: [Durable Objects](https://developers.cloudflare.com/durable-objects)

`Queue`
: [Queues](https://developers.cloudflare.com/queues)

`BR`
: [Browser Rendering](https://developers.cloudflare.com/browser-rendering/)

`ZT DNS`
: [Browser Rendering](https://developers.cloudflare.com/1.1.1.1/encryption/dns-over-https/make-api-requests/dns-json/)
: Specifically using the `Block malware` from [`1.1.1.1 for Families`](https://developers.cloudflare.com/1.1.1.1/setup/#dns-over-https-doh)

# More details

## Durable Object Handler

-   A unique one per browser is created
-   DO's state storage will store 1 public key
-   DO's state storage will keep track of each item for that browser/user is pending in queue
    -   Safety cut off for each queue item: timeout of (currently, but subject to change) 24 hours
        -   This stores the unique id to track the item, not the contents itself
-   On success of a queue item, it deletes it from the store
-   Once DO store is empty, it's fully deleted (and all WS closed)

## Web Socket Security

```mermaid
sequenceDiagram
    actor client
    participant clientWebauthn
    participant do

    client ->> clientWebauthn: generate key pair
    Note over client,clientWebauthn: ECDSA with P-521
    clientWebauthn ->> client: return public key
    client -) do: Send public key
    break if do already has a public key stores
        do -) client: reject
        Note over do,client: to allow for retry without reuse
    end
    do -) client: Returns unique DO id
    client -->> do: Connects via HTTP/Upgrade to WS
    client ->> clientWebauthn: sign "hello world"
    Note over client,clientWebauthn: ECDSA with SHA-512
    clientWebauthn ->> client: return signature
    client -->> do: Sends signature of "hello world"
    Note over client,do: DO verifies signature with saved public key
    break if signature fails
        do --x client: Terminate WS
    end
```

-   DO's state storage keeps only 1 public key
-   DO's state storage keeps track of open WS sessions with `approved` flag
    -   Only WS(s) with `approved` flag will receive queue data