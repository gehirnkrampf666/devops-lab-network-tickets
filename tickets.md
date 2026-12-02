# Tickets

Fill in one section per ticket. Write the hypothesis BEFORE you run the command that tests it.

## shop.clippy.test

- Symptom: shop not available 
- My hypothesis: "shop" is entirely unknown or doesnt get resolved to a real server
- Command that proved it, and what it showed:
- Cause: someone forgot that
- Fix: add the shop section like the others

## blog.clippy.test

- Symptom: bad gateway
- My hypothesis: server has been found but something afterwards has to be wrong. 
- Command that proved it, and what it showed:
- Cause: typo in the routing configuration
- Fix: correct the typo

## reports.clippy.test

- Symptom: reports creation get a timeout
- My hypothesis: its a http error code, so the error didnt happen on the creation part of the service. who ever is in the middle throws the error. 
- Command that proved it, and what it showed:
time curl -s -o /dev/null -w '%{http_code}\n' http://reports.clippy.test:8080
time curl -s http://127.0.0.1:9103

it showed the error gets thrown while the creation of the reports take longer


- Cause: gateway configuration
- Fix (now), and the better long-term fix: increase timeout time. but then obviously work on report creation. all the standard caching stuff, etc. or: dont send the report via http request. you could send them out later.

## admin.clippy.test

- Symptom: "admin unreachable, works on my machine"
- My hypothesis: i had no real hypothesis 
- Command that proved it, and what it showed: 
- Cause: backend and route mismatch. it worked on the admins computer because no routing(?)
- Fix, and why not 0.0.0.0: 0.0.0.0 gives access from everywhere eeeeveryone. we dont want that. 
