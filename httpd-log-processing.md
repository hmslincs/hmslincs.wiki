# Useful pipelines for processing httpd logs for reporting

## Unique IPs accessing the API

`grep -Ei 'GET /db/api/' | awk '{print $2}' | grep -Eiv '(crawl|search|google|yahoo|bing|spider|^10\.|^134\.174\.|^204\.68|146\.203|med\.harvard\.edu|miami\.edu)' | sort | uniq | wc -l`

## Unique IP-dataset pairs requesting dataset downloads

`grep -Ei 'GET /db/api/' | awk '{print $2,$8}' | grep -Eiv '(crawl|search|google|yahoo|bing|spider|^10\.|^134\.174\.|^204\.68|146\.203|med\.harvard\.edu|miami\.edu)'  | grep -E 'datasetdata/[0-9]+/(\?|$)' | sed -e 's/\?format=.*//' | sort | uniq | wc -l`