### SDK
```python
import realai
import pandas as pd

realai_client = realai.Client()
# Login
realai_client.authenticate("USER","PASSWORD")
print(realai_client.access_token)
```


### Raw
```bash
curl --location --request POST 'https://api.modelmarket.io/oauth/token' \
--header 'Content-Type: application/json' \
--data '{"username":<USERNAME>,
"password":<PASSWORD>}'
```
