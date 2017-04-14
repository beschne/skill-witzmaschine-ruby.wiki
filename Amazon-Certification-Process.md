Shortly after starting the certification process an automatic test was launched by Amazon. The source IP 72.21.217.154 can be mapped to Amazon.com Inc., Seattle, USA. 

All logs are retrieved from the Heroku logs.

## Upgrade to Heroku's Hobby pricing plan
```
2017-04-14T11:08:03.454124+00:00 app[api]: Scaled to console@0:Hobby rake@0:Hobby web@1:Hobby by user benno.schneider@gmail.com
2017-04-14T11:08:04.153641+00:00 heroku[web.1]: State changed from up to down
2017-04-14T11:08:05.171892+00:00 heroku[web.1]: Stopping all processes with SIGTERM
2017-04-14T11:08:05.349978+00:00 heroku[web.1]: Process exited with status 0
2017-04-14T11:08:05.225696+00:00 app[web.1]: [4] === puma shutdown: 2017-04-14 11:08:05 +0000 ===
2017-04-14T11:08:05.181777+00:00 app[web.1]: [4] - Gracefully shutting down workers...
2017-04-14T11:08:05.225727+00:00 app[web.1]: [4] - Goodbye!
2017-04-14T11:08:05.982445+00:00 heroku[web.1]: Starting process with command `bundle exec puma -C config/puma.rb`
2017-04-14T11:08:08.960400+00:00 app[web.1]: [4] Puma starting in cluster mode...
2017-04-14T11:08:08.960416+00:00 app[web.1]: [4] * Version 3.8.2 (ruby 2.2.0-p0), codename: Sassy Salamander
2017-04-14T11:08:08.960421+00:00 app[web.1]: [4] * Min threads: 5, max threads: 5
2017-04-14T11:08:08.960422+00:00 app[web.1]: [4] * Environment: production
2017-04-14T11:08:08.960422+00:00 app[web.1]: [4] * Process workers: 2
2017-04-14T11:08:08.960423+00:00 app[web.1]: [4] * Preloading application
2017-04-14T11:08:09.072113+00:00 app[web.1]: [4] * Listening on tcp://0.0.0.0:47957
2017-04-14T11:08:09.073157+00:00 app[web.1]: [4] Use Ctrl-C to stop
2017-04-14T11:08:09.078354+00:00 app[web.1]: [4] - Worker 0 (pid: 6) booted, phase: 0
2017-04-14T11:08:09.080336+00:00 app[web.1]: [4] - Worker 1 (pid: 9) booted, phase: 0
2017-04-14T11:08:10.193841+00:00 heroku[web.1]: State changed from starting to up
```
## First check by Amazon
The first request is valid and served within 371ms. 
```
2017-04-14T11:11:11.025453+00:00 app[web.1]: I, [2017-04-14T11:11:11.025333 #9]  INFO -- : tellMeAJoke processed
2017-04-14T11:11:11.028948+00:00 app[web.1]: 72.21.217.154 - - [14/Apr/2017:11:11:11 +0000] "POST / HTTP/1.1" 200 961 0.3339
2017-04-14T11:11:11.030282+00:00 heroku[router]: at=info method=POST path="/" host=witzmaschine.herokuapp.com request_id=39221a94-2258-4929-86ee-b8d907ffdbdb fwd="72.21.217.154" dyno=web.1 connect=0ms service=371ms status=200 bytes=1597 protocol=https
```
The following request are no intends.
```
2017-04-14T11:16:22.734772+00:00 app[web.1]: 72.21.217.84 - - [14/Apr/2017:11:16:22 +0000] "POST / HTTP/1.1" 200 77 0.3181
2017-04-14T11:16:22.757826+00:00 heroku[router]: at=info method=POST path="/" host=witzmaschine.herokuapp.com request_id=615d1ca0-d50b-42ea-b71e-fd8fee92a2ea fwd="72.21.217.84" dyno=web.1 connect=0ms service=320ms status=200 bytes=712 protocol=https
2017-04-14T11:16:24.497702+00:00 heroku[router]: at=info method=POST path="/" host=witzmaschine.herokuapp.com request_id=5fd87dab-0795-476f-ba84-55d46a2030f4 fwd="72.21.217.84" dyno=web.1 connect=0ms service=738ms status=200 bytes=712 protocol=https
2017-04-14T11:16:24.496689+00:00 app[web.1]: 72.21.217.84 - - [14/Apr/2017:11:16:24 +0000] "POST / HTTP/1.1" 200 77 0.7371
2017-04-14T11:16:25.022284+00:00 heroku[router]: at=info method=POST path="/" host=witzmaschine.herokuapp.com request_id=98f69977-19b2-457a-9802-906314d92b73 fwd="72.21.217.84" dyno=web.1 connect=0ms service=282ms status=403 bytes=641 protocol=https
```
Now we get requests with missing and invalid Signature CERT Chain URLs. 
```
2017-04-14T11:16:25.013599+00:00 app[web.1]: E, [2017-04-14T11:16:25.013452 #6] ERROR -- : Missing "SignatureCertChainUrl" or "Signature" header but signature validation is enabled
2017-04-14T11:16:25.021206+00:00 app[web.1]: 72.21.217.84 - - [14/Apr/2017:11:16:25 +0000] "POST / HTTP/1.1" 403 - 0.2021
2017-04-14T11:16:25.253969+00:00 app[web.1]: E, [2017-04-14T11:16:25.253869 #6] ERROR -- : Missing "SignatureCertChainUrl" or "Signature" header but signature validation is enabled
2017-04-14T11:16:25.254549+00:00 app[web.1]: 72.21.217.84 - - [14/Apr/2017:11:16:25 +0000] "POST / HTTP/1.1" 403 - 0.0018
2017-04-14T11:16:25.485098+00:00 heroku[router]: at=info method=POST path="/" host=witzmaschine.herokuapp.com request_id=ac0f9fbf-7816-4342-98c9-64ffc14becfc fwd="72.21.217.84" dyno=web.1 connect=1ms service=4ms status=403 bytes=641 protocol=https
2017-04-14T11:16:25.480839+00:00 app[web.1]: E, [2017-04-14T11:16:25.480750 #6] ERROR -- : Invalid signature URL: [https://s3.amazonaws.com/blah.api/echo-api-cert-3.pem]
2017-04-14T11:16:25.481663+00:00 app[web.1]: 72.21.217.84 - - [14/Apr/2017:11:16:25 +0000] "POST / HTTP/1.1" 403 - 0.0035
2017-04-14T11:16:25.255732+00:00 heroku[router]: at=info method=POST path="/" host=witzmaschine.herokuapp.com request_id=a675f06f-258d-4642-9756-81e0a5df6b2c fwd="72.21.217.84" dyno=web.1 connect=0ms service=11ms status=403 bytes=641 protocol=https
```
At last a wrong signature.
```
2017-04-14T11:16:26.096211+00:00 app[web.1]: E, [2017-04-14T11:16:26.096102 #6] ERROR -- : Signature is invalid
2017-04-14T11:16:26.113787+00:00 app[web.1]: 72.21.217.84 - - [14/Apr/2017:11:16:26 +0000] "POST / HTTP/1.1" 403 - 0.3731
2017-04-14T11:16:26.136902+00:00 heroku[router]: at=info method=POST path="/" host=witzmaschine.herokuapp.com request_id=f61c5ec1-1d59-436b-98d7-914e02840a59 fwd="72.21.217.84" dyno=web.1 connect=0ms service=374ms status=403 bytes=641 protocol=https
```
By answering these requests with 403 we should have passed this test.