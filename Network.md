# Production networks

|Subnet|Node|Address|Node|Address|VLAN|
|---|---|---|---|---|---|
|10.20.0.0/24|Traefik0|.10|Web-ui|.20|20|
|10.30.0.0/24|Web-ui|.20|Traefik-2|.30|30|
|10.40.0.0/24|Traefik-2|.30|API|.40|40|
|10.41.0.0/24|Traefik-2|.30|LLM|.41|41|
|10.50.0.0/24|API|.40|ChromaDB|.50|50|
|10.51.0.0/24|API|.40|MySQL|.51|51|
|10.60.0.0/24|ChromaDB|.50|MySQL|.51|60|
