## http://13.54.61.35:8080/api/probedata/

This endpoint is used to upload data from a probe.

### POST create

**Data format**

Note: Not all of the data needs to be entered.  However the key must be correct.


```
{
	"experience": "I hate flowers, they annoy me and give me hayfever.",
	"identity": "Scrooge, concrete",
	"probe_id": 1,
	"datadate": "2008-10-29 14:56:59",
	"sentiment": 0.5
}
```

**Responses**

Success

```
{
  "status": 0,
  "message": "Probe data added successfully"
}
```
