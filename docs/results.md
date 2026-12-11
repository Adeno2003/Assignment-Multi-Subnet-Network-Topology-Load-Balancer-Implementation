# Network test results

GitHub Actions ran Docker Compose on Ubuntu and opened the dashboard in Chrome. The tests below passed on December 11, 2026. [Completed run and evidence download](https://github.com/Adeno2003/Assignment-Multi-Subnet-Network-Topology-Load-Balancer-Implementation/actions/runs/48898887847) · [Tested application commit](https://github.com/Adeno2003/Assignment-Multi-Subnet-Network-Topology-Load-Balancer-Implementation/commit/d3cf26dd67fe81b6f6788453644b6d3722e3c573)

| Check | Observed result |
| --- | --- |
| Nginx configuration | `nginx -t` passed inside the running gateway. |
| Backend health | `GET /healthz` returned HTTP 200 with `{"status":"ok","node":"app1"}`. |
| Subnet membership | The gateway joined both subnets. Each backend joined only the internal `172.28.20.0/24` network. The public subnet was `172.28.10.0/24`. |
| Host port bindings | The gateway published `127.0.0.1:8080 → 80/tcp`. Both backend port-binding lists were empty. |
| Direct access from the public subnet | A test container on the public subnet tried port 9000 at each known private backend address. Both connections were blocked. |
| Round robin | Ten HTTP 200 responses alternated, starting with app2, then app1. Final counts were app1 = 5 and app2 = 5. |
| Least connections | While app1 held one request open, app2 answered all four short requests. The long request completed too. |
| One backend stopped | With app2 stopped, app1 answered all ten requests with HTTP 200. Zero failed requests in this sample. |
| Backend restarted | After app2 returned, the next ten requests alternated again. Each backend answered five. |
| Browser | Clicking **Send 10 requests** produced ten HTTP 200 responses, ten visible result rows, a 5/5 summary and zero console or unhandled page errors. |

To inspect the evidence, open the run above and download **network-qa**. It contains the network results, browser results, dashboard screenshot, service list and Nginx logs. The test scripts are [qa/verify.py](../qa/verify.py) and [qa/browser.py](../qa/browser.py).
