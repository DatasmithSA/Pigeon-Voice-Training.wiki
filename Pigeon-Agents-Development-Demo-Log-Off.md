As mentioned in previous process flows, the operator has the option of signing off from the system by issuing the "sign me off" command. The Voice Application will then enter the Log Off process.

[[/images/demo/Pigeon-Voice-Demo-Log-Off.png]]

**Yellow** nodes in the flow chart indicate sub-processes.
**Blue** nodes indicate prompts that the device speaks out to operator.
**Red** links between nodes indicates an operator's response.
**Transparent** nodes indicate background software logic that happens without interaction from the user.

* **Confirm Sign Off:** the device prompts the operator to confirm that he/she wants to sign off by asking "Sign off" and the operator ID e.g. "Sign off John?". At this point the operator can either confirm or cancel out of the sign off process:
  - **Cancel:** if the operator responds with "no", the Voice Application will exit the Log Off process and return to which ever process that initiated the Log Off Process e.g. Get Picking Data or Picking process.
  0 **Confirm:** the operator confirms by saying "yes", the Voice Application will continue to the next state.
* **Call LutLogOffAgent:** 

