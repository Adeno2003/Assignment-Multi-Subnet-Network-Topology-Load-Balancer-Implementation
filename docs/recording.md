# My six-minute walkthrough

Before recording, run `docker compose up --build -d --wait`. Keep the [dashboard](http://127.0.0.1:8080), the [network diagram](../README.md#how-the-two-subnets-work), and a terminal open. Record your screen and webcam together. Read the regular text aloud. Use the italic text as screen cues.

## 0:00–1:30 | Show the two networks

*Show the README diagram. Open compose.yaml and point to the networks and the single ports entry.*

Hi, my name is Aden. My project lets me send traffic to one address and see two servers take turns answering. I’ll show which server answers, then turn one off and see what happens.

The front door is Nginx. My browser connects to it on port 8080. Nginx also has a connection to the private network, where the two Python servers live. Their names are app1 and app2. Each one listens on port 9000 inside Docker.

Here’s one thing I checked in the setup. Only Nginx publishes a port on my computer. The two apps are only on the private network. In the first Nginx configuration, the backend addresses were looked up when Nginx started. In the final version, Nginx can ask Docker for an updated address. The gateway also has a short timeout so a failed connection can be retried on the other server.

## 1:30–3:00 | Send traffic

*Open the dashboard. Select Round robin, click Send 10 requests and point to two neighboring rows. In F12 → Network → Fetch/XHR, click the button again and open one response.*

I’m sending ten requests to the same address. Watch the backend column. This row says app1. The next says app2. Round robin means they take turns. With both servers available and no other traffic, I expect five answers from each. A 200 means the request worked.

Here in Network, I can see what the browser received. The JSON tells me which server answered. The X-Backend header gives me the same name. I can also open the health check and see which server answered it.

*Open http://127.0.0.1:8080/healthz. Then show the least-connections entry in the saved test results.*

There’s a second option called least connections. It helps when one request takes longer. In the test, one server starts a four-second job. While it’s busy, four short requests go to the other server. That shows why a simple five-five count by itself doesn’t prove that rule works.

## 3:00–5:15 | Stop one server and check the private network

*Run the first command. Keep Round robin selected and click Send 10 requests. Show Network and the HTTP column. Then restart app2.*

```sh
docker compose stop app2
```

I just stopped app2. I’m leaving the browser at the same address. The next ten rows should all say app1. The user can still get an answer because the gateway has another backend it can use. In the gateway logs, I can see if a request needed another try.

```sh
docker compose logs --tail=15 gateway
docker compose start app2
```

*Wait a few seconds. Click Send 10 requests again and point to app2. Open Console and check the page. In the terminal run the next commands.*

```sh
docker compose ps
docker compose port app1 9000
docker compose port app2 9000
```

Now both names are back. Here’s how I check the other part of the assignment. Docker shows a host port for the gateway. When I ask for the host port of either app, there’s no published port. The network test also used a client on just the public subnet. It tried the known private address of each demo server, and those direct connections were blocked.

## 5:15–6:00 | What the tests mean

*Show the QA results and finish on the dashboard.*

The tests answer three questions. Did both servers share the traffic? Did a customer still get a good response while one server was down? And could a client on the public side reach a backend directly? The first two should work. Blocking the last one is the correct result.

The part that helped me understand this was stopping app2 and keeping the browser open. I had one address the whole time. Nginx changed where it sent the traffic behind that address. The two backends help with a backend failure, but there’s still one gateway. If that gateway goes down, the browser loses its way in. Thanks for watching.

## Canvas submission

Paste your own video URL and update the times to match your recording.

```text
Week 03 Hands-On Assignment
Live demo: N/A - Local Docker architecture
Repository: https://github.com/Adeno2003/Assignment-Multi-Subnet-Network-Topology-Load-Balancer-Implementation
Video: [my unlisted or public recording URL]

0:00 - Topology and configuration review
1:30 - Traffic distribution and HTTP output
3:00 - Failover, recovery and subnet isolation
5:15 - Test results and takeaway
```
