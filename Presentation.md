### Dear Manager,

First of all, thank you very much for giving me the chance to have this assignment, which I cherish very much. I'm always looking forward to join RingCentral.

After received this assignment, I did some pre-work as follows:

**1. First, I used the test account from assignment to get familiar with Service Web, sorted out the use of every function modules, also listed out every single function node in Service Web.**

 Service Web Function Nodes Mind Map Picture: [Service Web Function Nodes Mind Map](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/Service%20Web.png)

Service Web Function Nodes Mind Map File: [Service Web Functions Nodes.xmind](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/Service%20Web.xmind)

Service Web Function Module Mind Map Picture: [Service Web Function Module Mind Map](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/Service%20Web%20Function%20Module.png) (The Picture is large, requires to scroll down a little after enter the page )

Service Web Function Module Mind Map File: [Service Web Function Module.xmind](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/Service%20Web%20Function%20Module.xmind)

**2. Secondly, I tried to gather all relevant information about Service Web and other internal systems of RingCentral as much as possible, and learned it detailly, then sorted out the RingCentral's mainly internal systems architecture diagram and E-R diagram of Service Web, also identified how data flows between function modules of Service Web.**

![RingCentral's Mainly Internal Systems Architecture Diagram](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/RingCentral's%20Mainly%20Internal%20Systems%20Architecture%20Diagram.png)

![E-R diagram of Service Web](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/E-R%20diagram%20of%20Service%20Web.png)

Based on the above preliminary understanding of the company's business and system functions, I began to deal with this assignment.
 
At the beginning of identifying pain points, I found that with existing information, is hard to identify the specific causes of pain points as well as the rules for checking phone number configuration errors. 

As a product manager, I think is very important to clarify the requirements, rather than determine the requirements through speculation, so I asked HR for further details.

![HR's Reply](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/HR's%20Reply.png)

After receiving HR's reply, I learned the specific causes and error checking rules of the pain point, also it can be inferred that this is a common requirement through '70% of admins report experiencing this problem', so I began to break down requirements to solve this pain point.

In essence, the root cause of this pain point is **the lack of location information of end-users**. Ideally, the solution should be prioritized as follows:

1. Obtain the location information of end-users from the upstream system through API, such as OA system, ERP system, etc;
2. If there is no upstream system, seek other automatic end-users' location acquisition methods, such as cookies;
3. If there is no automatic acquisition method, seek a way to obtain the location information of the end user before the administrator assigns the number to them.

The above three methods can solve the pain points at the source, and avoid the subsequent consumption of resources to a great extent.

However, these methods still need further requirements collection and discussion, so I began to design functions by existing information.
  
After consulting the existing collected information, I noticed that **Muti-Site** Function can be the carrier of location information collection for end-users, pain point can be solved by checking if end-user's number attribute equals its site, but since my existing standard version Service Web does not have this function,I can only seek another way to collect end-users' location information. 

Also, I noticed that the **E911** function can provide end-user's location information, but I didn't use E911 to solve the pain point after consideration, because I was not sure about the usage habits of admin and end-users on the E911 function and whether the address they filled in can be used as the verification of number attribution.

By operating the system,I found that the **'Department'** in Service Web exists only as a single field and it can only be edited through text-box. which is unreasonable. **if I could make 'Department' into a functional module, add location attributes in it, and allow admin to add end-users into this module, in this case, when admin is adding a new end-user, by selecting its department belonging, the pain point will be solved.**

Therefore, I outputed the **PRD of optimize end-user's phone number configuration process by 'Department Management'**.

[PRD of optimize end-user's phone number configuration process by 'Department Management'](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/Version.1-PRD-End%20User's%20Phone%20Number%20Configuration%20Optmization.pdf)

However, there are still some doubts about this implementation method. First, it is hard to determine whether admin knows the user's department when adding users. Second, the workload is too large for a single iteration.

**Therefore, I tried to solved this pain point in an easier way, and implemented it by simply letting end-users to fill their location when they are activing their account. **So I outputed the **PRD of optimize end-user's phone number configuration process by 'Filling Location during Active End-User's Account'**.

[PRD of optimize end-user's phone number configuration process by 'Filling Location during Active End-User's Account'](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/Version.2-PRD-End%20User's%20Phone%20Number%20Configuration%20Optmization%20.pdf)

In general, the final choice of which way to solve this pain point remains to be further discussed and analyzed. I hope to have the opportunity to get into next round of interview and discuss it detaily with you.

The Axure Prototype File of these two PRDs are as follows:

[Service Web.rp](https://github.com/Lirc1024/RingCentral-Assignment/blob/main/Service%20Web.rp)

### Sincerely,

### Alex Lee