[Website](https://data.sanjoseca.gov/home)  
Open data resources pertaining to the city of San Jose, CA.



```python
def get_sjodp(url):
    
    # Author: Julius Cheng
    
    js  = json.loads(requests.get(url).text)

    cols = []
    for item in js['result']['fArray']:
        if not item.get('fHeader'):
            break
        cols.append(item['fStr'])

    data = [[] for col in cols]
    for i, item in enumerate(js['result']['fArray']):
        if item.get('fHeader'):
            continue
        else:
            data[i % len(cols)].append(item['fStr'])

    data_dict = dict(x for x in zip(cols, data))
    return data_dict
```