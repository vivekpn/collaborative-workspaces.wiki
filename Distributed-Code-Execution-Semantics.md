1) Whenever a user wants to execute the code, he presses the run button.
2) On run, all the active users receive a run request. A popup asks for yes/no response.
3) If the waiting user receives N yes responses within a time period, the code in the editor is executed and the result is distributed across.
4) In case if the user fails to receive all the N responses within the time period, the request is dropped. In this case, the user needs to raise a new run request.
5)  


-----------
1) The peer sends a request to run (RunREQ) to every other active peers.
2) Active peers will get an option to select ok (ImOK) or not ok (NotOK).
3) The peer waits for N-1 ok (ImOK) messages. Once it gets N-1 ok (ImOK) messages, it starts to execute.
4) If it receives one or more not ok (NOK) messages, the request is failed. It will have to request again.
5) Even after certain time, if it doesn't receive ok (ImOK) from all other peers, and also not any not oks (NOK)s so far, then we will assume the default response of ok (ImOK) and start executing.

Scenario 2:
You get a request (RunREQ) from another peer when you are currently running.
1) You reply with a not ok (NOK) message to its run request (RunREQ).

