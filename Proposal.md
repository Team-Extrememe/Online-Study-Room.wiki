# 1. Proposal  
  
![](https://github.com/Team-Extrememe/Online-Study-Room/blob/main/Images/proposal.jpg)  

**Introduction**  
  
With the outbreak of Covid-19, e-learning has become the mainstream of education mode, and its advantages and disadvantages have also become clear to the stakeholders. Given the information from peer-reviewed papers and individual interviews, students were having difficulties concentrating when doing online study at home both during the classes and after the classes. Hence, the purpose of this project is to help students to focus on study during the online learning period, and bring better learning efficiency by using our proposed solution. By the end of the semester, we hope to develop deeper understanding about all aspects of social and mobile computing and obtain more knowledge on the ways to iterate and develop each level of fidelity prototypes.  
  
**Domain/Problem Space**
  
The domain where our team will focus is online self-directed learning. The specific problem that our team will explore is how to keep students concentrated when studying online. 

After reviewing the literature in related fields, we found that online-learning students generally had the problem of insufficient self motivation. Xiaobing's research shows that in the process of online learning, it is difficult for teachers to supervise students through the screen, which results in students’ lack of concentration and the reduction of the learning outcome. (Zhu et al., 2020) In addition, Gillian experienced two learning environments of offline learning and online learning with the same student group. The students’ feedback showed that in the process of online learning, it was difficult to concentrate due to the lack of interaction. In an online learning environment, the lack of the interaction with the tutor will lead to the unsolved students’ questions, and impact their learning enthusiasm. (Gillian & Ian, 2016)

Based on our literature review, our team believes that there are two main ways to improve online learning motivation. The first one is to enhance the supervision effect of online learning, and the second one is to enhance the interaction of online learning. 

Then, our team conducted two-rounds’ interviews with the students who had online learning experience to dig the problem deeper. (The interview results could be found at the appendix page.) Our interviews indicate that most of the interviewees thought that they could significantly improve their attention if other students could accompany them to study. In addition, most of them expressed interest in the online self-study room that supports multiple people to study together, although they had not heard of similar applications before. Some interviewers expressed concerns about the excessive number of people joining in one self-study room. They hoped to have the ability to limit the number of people to keep them relaxed in the learning process. More details will be introduced in the next section.

**Design Opportunity / Concept / Justification**
  
Our concept ‘Online Study Room’ is based on both literature reviews and two rounds’ interviews. In the literature review, we explored several factors impacting online learning outcomes, including learning environment, visualization tools, virtual communities, gamification and so on. In Laura Benvenuti, Els Rogier and Gerrit C. van der Veer’s work, they proved the importance of the online learning environment in remote academic education by creating a ‘Webculture’ course. (Benvenuti, Rogier, C. van der Veer, 2012) And in Ernesto Pacheco-Velazquez’s paper, he illustrated how gamification helped students develop self-directed learning habits. (Pacheco-Velazquez, 2020) In our first-round interviews, we summarized four themes that would influence students online learning outcome, including  

a The difficulty of concentration (Participant A: “Sometimes my mind wanders when attending online class, because it is not face-to-face.”)  
b The unfriendly tools (Participant C: “Online tools are new to me and I do not know how to use them.”)  
c Poor interactions/communications (Participant F: “Offline learning has a strong learning atmosphere, and there is no need to worry about the 
Internet. You can communicate at any time. Otherwise, you will feel like you are learning by yourself, such as watching YouTube tutorials.”)   
d Delayed feedback (Participant E: “I think it is more direct to exchange opinions when studying face-to-face, because everybody can exchange opinions 
with each other very quickly. When I ask a question I can get an immediate response. Sometimes it can even be expressed in body language.”).  

At this stage, these four problems could not be entirely solved by our team. For example, in terms of the unfriendly tools, we are unable to solve it completely since using which kind of tool totally depends on the teaching team. As for the delayed feedback, this kind of situation happens in both online learning and face-to-face teaching. Therefore, we finally determined to focus on the concentration problem, and conducted a second-round interview to get more inspirations.   

As predicted, the difficulty of concentration during the online learning process is a common problem. (Participant H: “I think one of the reasons is self-control. The second reason is the noise and visual environment, such as when turning on the camera is not compulsory. The third reason lies in the learning content. The fourth reason is the teaching method used by teachers.”) Other detailed suggestions including:  

a A good learning atmosphere can improve learning efficiency (Participant J: “Self-study at home is not as effective as the library, and it is difficult to keep the state of learning. This is because seeing others learning in the library will give me a feeling of urging myself.”)  
b Restrict the permissions of computers and mobile phones from browsing irrelevant websites or apps to ensure that users can focus on learning   (Participant I: “If the software mentioned above can prevent me from doing things except concentrating on my study, I think I will be interested.”)
c Users are able to supervise each other (Participant K: “I hope I can study with my friends and supervise each other.”)  
dMost interviewees are not resistant to open the camera (Participant L: “I think the solution right now that could solve the concentration issue is to mute all the students during teaching and ask the students to turn on their camera and mic to participate in the activities.”)  

Based on these information, we proposed our concept ‘Online Study Room’, which aims to solve the online students’ concentration problem by creating an online learning environment and the gamification system. Users are able to create their own study room, where the minimum number of participants is 2. Once they set the time for study, all websites and apps that are not relevant to learning will be locked. To make it more like a real library, users are able to open their cameras to be supervised by their peers. There is also a rewarding system to encourage students after they accomplish their goals.   

Our target audience are all Australian external students who have a limited attention span, and would like to improve their learning efficiency by studying with other people in a quiet environment.  

**Social & mobile theory**  

Students live in different regions and even in different countries, but when they meet together in a virtual classroom, an environment that promotes cooperation and knowledge sharing will emerge (Lisl Zach, & Denise E. Agosto, 2009). When students know that their activities are valued by others, such as teachers and group members, they will be more motivated to participate in learning activities (Michael.B et.al.,2013). Therefore, collective experience may generate a complete motivation that prompts them to pay more attention to learning activities. In the case of collectiveness, learning partners are an important source of feedback (Michael.B et.al.,2013).  

The use of mobile technology in education can motivate young people to learn and encourage independent and cooperative learning experiences (J. Attewell, 2005). Some users pointed out, “This is a great opportunity to learn and help others.” At the same time, the article also concludes that mobile learning helps learners stay focused for a longer period of time. Research observations show that when it is usually difficult to concentrate for 15 minutes, testers will concentrate for up to 2 hours when they use the mobile device to study (J. Attewell, 2005). But it is undeniable that there are disadvantages to using mobile learning. As Chen et.al (2012) proposed, learning is not simply achieved through tools. Excessive addiction to mobile phone social software will lead to the opposite result, and we should consider this aspect in the subsequent design.  

**Review Existing System**  

There are many applications on the market focusing on improving students’ attention. We refer to these designs that inspired us.  

**Forest**  
The core of this application is the relationship between the phone and time. Forest has two focus modes, one is deep focus, which is also the classic mode of forest. After turning on this mode, mobile phones cannot be used. The other is the working mode, the user can set the mode to use other applications after the mode is turned on. The advantage of this software is that there is an incentive system in the system. Gold coins can be rewarded for completing focused tasks, and the coins can also be exchanged for real trees, planting saplings in the real world, and contributing to public welfare and environmental protection. Secondly, the timing of the software is by minutes. As one of the users, I think the hourly setting is easier to give myself a hint of potential rest when using it. Incentive system and time setting could be used as reference points for our subsequent design. However, the software does not provide too many social functions.  
**UQ Study Bubbles**  
UQ Study Bubbles is a community-led project launched by UQ, to provide external students who are affected by travel restrictions to meet with other students and support each other from the same area (UQ life, n.d.). The software provides bubbles in different regions, and users can add them freely. Through this platform, users can communicate with each other, make new friends, and obtain sufficient information and resources at the same time. However, it seems that due to insufficient publicity, there is little communication information on the platform page. In short, We can refer to whether to add classified study rooms for users in the furdesign, for example, students of the same course will be in the same study room.  

**Multiple concepts——Online class assistant**  

Our team is also exploring other ideas. Our initial idea ‘the online class assistant’ is to help students strictly control their mobile phones during the online class process, while using eye tracking technology to achieve the purpose of improving attention. The more detailed function is that the user needs to scan the QR code before the course starts, and the QR code will lock part of the user's mobile phone program for the entire course time through some settings by this application. Secondly, during class, the eye-tracking technology will send out signals based on whether the user's line of sight is focused on the screen. However, because this idea is too strict to control users, it will probably result in user resistance. Secondly, based on the current research level of the team, eye tracking technology is difficult to realize, so in the group discussion, our team abandoned this idea.  

**Plan of Work**  

1. Initial Requirements & Design (Week 7 & Week 8)  
* Do more research on initial system requirements to support the major feature of team ideas  
* Design personas, user scenarios and storyboard with AI or Photoshop  
* Design low fidelity prototype with Miro or sketch on paper based on the feedback obtained from the previous interviews on week 6  
* Interview with the interviewees who participated in previous interviews to test (Think Aloud) and modify low fidelity prototype  

2. Prototype & Initial Evaluation (Week 9 & Week 10)   
* Design the medium fidelity prototype with Invision, Adobe XD, Figma or Axure based on the modified Low-Fi prototype.  
* Using both qualitative and quantitative methods such as Time on Task, Co-design Walkthrough to evaluate Med-Fi prototype  
* Aggregate all evaluation outcomes and analyze the results  
* Modify the medium fidelity prototype.  

3. Iteration & Formal Evaluation (Week 11) 
* Design high fidelity prototype according to the evaluation results from medium fidelity prototype (code if necessary)  
* Use both qualitative and quantitative methods like SUS and Heuristic Evaluation to evaluate Hi-Fi prototypes.  
* Combine the test results of Med-Fi to evaluate whether each operation meets the user’s expectations.  

4. Final Prototype (Week 12) 
* Modify the Hi-Fi prototype and create final version prototype  
* Prepare the final presentation according to the final prototype.  

**Team**  

Runxing Li  
He is in his last year of software design, and it is his first time taking a course as a leader.   
Strengths: front-end design and development, basic database management, UX design, and user testing  
Weakness: less experience with back-end programming.  
Aspirations and Goals: he is looking forward to overcoming any difficulties that might occur during the team development process. By the end of the semester, he wishes he can gain more design experience and improve critical design thinking by contributing to building the prototype. Furthermore, he wants to use the leading experience at the end of this course to improve the level of communication skills, so he could do better in any coming group work in future career. He is also welcome to learn any new software or prototyping tools if needed.  

Di Kang  
Strength: he is willing to take the time to learn some new tools or knowledge. Also, he is good at regulating emotions and analyzing problems. He can help the team leader to coordinate the team members.   
Weakness: he is not good at drawing and can only provide limited support to the team in interface design, especially picture design.    
Aspirations: Di Kang hopes to learn the whole process of designing a specific product from an initial idea through continuous iteration and evaluation through this teamwork.  He  hopes to participate actively in the design to improve his UI and UX design capabilities.  

Yiwei Zhao  
She is a second-year Interaction Design student.   
Strength: being a team leader in multiple courses like DECO7180, DECO7110, DECO7381, she is good at organization. She does well in graphic design and conducting user tests.   
Weakness: her programming level is limited, especially for the backend part. And her analyzing skills should also be improved, which is the reason that she is responsible for documentation this semester.   
Aspirations: through working on this project, she would like to experience the process of research, ideation, design and implementation, and it will be better if the project could be added into the portfolio for future employment.  

Fangjie Zhu  
He is a second-year postgraduate majoring in Information Technology. He is the leader of the research part in the project.   
Strength: he is good at reviewing literature to support the team's ideas. In addition, he is familiar with the front end and most mainstream programming languages during the two-year study period, so he can contribute a lot in the programming part if necessary. Weakness: he has some shortcomings in interactive design and creativity.   
Aspirations: he hopes to improve his design ability. Therefore, he will try to design the user interface with the help of other members in this project.  

Xueli Bai  
She is pursuing an interaction design master's degree at The University of Queensland.  
Strength: She is a huge fan of drawing, and also a person who is open to new experiences and has the bravery to take risks and produce new works of art. Her undergraduate studies in design are also relevant.  
Weakness: she appears to be more skilled in design than programming.  
Aspirations: she wants to learn about the ideation, design, and implementation processes by working on this project.

Yuchen Liu  
Strength: she is the one with imagination and strong execution ability. Whenever Yuchen has any new idea, she will immediately verify the credibility of this idea. Can help the team build more new ideas. Besides, her strong logical thinking ability can help a product build a complete closed loop.  
Weakness: recently, due to internship reasons, she cannot reasonably balance study and work. Sometimes she finishes the assigned team work late at night, so that teammates cannot match the same time to study together.  
Aspirations: Yuchen hopes to learn how to become a qualified product manager through a project. With the goal of becoming a PM, she wants to know what capabilities a product manager needs and what does the product manager need to do in each project.  

**References**  

Attewell, J. (2005). Mobile technologies and learning [Ebook]. e Learning and Skills Development Agency. Retrieved 2 September 2021, from https://www.lsda.org.uk/files/pdf/041923RS.pdf.   

Baker, M., Andriessen, J., & Järvelä, S. (Eds.). (2013). Affective learning together : Social and emotional dimensions of collaborative learning. ProQuest Ebook Central https://ebookcentral-proquest-com.ezproxy.library.uq.edu.au  

Benvenuti, L., Rogier, E., &  C. van der Veer, G. (2012). E-learning in a distance
learning curriculum: a workplace approach. In Proceedings of the 30th European
Conference on Cognitive Ergonomics (ECCE '12) (pp. 185-188). New York, USA: Association for Computing Machinery. doi:https://doi.org/10.1145/2448136.2448177  

Chen, I-Jung; Chang, Chi-Cheng; Yen, Jung-Chuan. (2012). Effects of presentation mode on mobile language learning : a performance efficiency perspective. Australasian Journal of Educational Technology, 28(1), 122–137. https://doi.org/10.14742/ajet.887   

Female freelancer sitting at table and working on laptop [Image] (March 2021). Retrieved from https://www.pexels.com/photo/female-freelancer-sitting-at-table-and-working-on-laptop-7147695/  

Gillian, M. B., & Ian, B. (2016). DISTANCE LEARNING Student transition from face-to-face to distance learning. ACM Inroads, 7(1), 24–25. doi:10.1145/2875439  

​​Lisl Zach, & Denise E. Agosto. (2009). Using the Online Learning Environment to Develop Real-Life Collaboration and Knowledge-Sharing Skills: A Theoretical Discussion and Framework for Online Course Design. Journal of Online Learning and Teaching, 5(4), 590.  

Pacheco-Velazquez, Ernesto. (2020). Using Gamification to Develop Self-Directed Learning. In Proceedings of the 2020 International Conference on Education Development and Studies (ICEDS 2020) (pp.1-5). New York, USA: Association for Computing Machinery.  
doi:https://doi.org/10.1145/3392305.3396899

UQ life. (n.d). studybubbles. Retrieved from the University of Queensland: https://life.uq.edu.au/studybubbles.   

Xiaobing, Z., Bo, Z., Qubo, Y., Silan, Z., Zhihua, H., & Luyun, C. (2020). The Integrated Model of Online and Offline Education and Training of Student Activists. Paper presented at the Proceedings of the 2020 International Conference on Cyberspace Innovation of Advanced Technologies,Guangzhou,China.doi:https://doi-org.ezproxy.library.uq.edu.au/10.1145/3444370.3444628  

# 2. Proposal Apendix  
**Appendix A** -  First-round Interview Affinity Diagram  
Miro link: https://miro.com/app/board/o9J_l0eglh8=/  

![](https://github.com/Team-Extrememe/Online-Study-Room/blob/main/Images/1631676157(1).png)  

![](https://github.com/Team-Extrememe/Online-Study-Room/blob/main/Images/miro2.png)  

![](https://github.com/Team-Extrememe/Online-Study-Room/blob/main/Images/miro3.png)  

**Appendix B** - Second-round Interview scripts  

Participant G - （ Male， IT）

1. **What difficulties do you have in taking online classes?**

a. Sometimes the teacher's accent is not easy to understand, the class is not interactive, and the lack of concentration

2. **Do you think you study effectively by yourself or with your teammates, especially online learning?**

a. Depends on teammates. But if my teammates are reliable, I prefer to study together. 

3. **What software do you usually use when communicating with your teammates？**

a. Zoom，QQ，Wechat

4. **Have you used other similar software for co-learning with group members?**

a. Never tried.

5. **So why do you use all three? What attracted you to them？**

a. Usage habit. I find it very convenient for daily use. We will use wechat to chat, and then use QQ to share files. Finally, Zoom is needed to share the screen in real time. None of these can be done with one software.

6. **What changes do you think should be made in class that will increase your concentration?**

a. It may be that students need to force the camera to turn on, so that it feels like it will effectively improve concentration.

7. **Would you use that kind of software if you could study with a lot of people in the same class?**

a. Do you mean many students? I don’t think I will use it. There are too many people, lack of privacy, and noisy discussions. But if I can choose the number of people independently, such as the number of groups, 2-5, I think it is a good choice.  

**Participant H Female Undergraduate Majoring in English Literature**  

**Introduction:** We would like to find design opportunities in the online learning domain, especially for the students’ concentration problem. We need your experience to inspire us. All your information and answers will be confidential.  

**Q: Can you briefly introduce your experience of online learning?**  
A: Because of covid-19, I had to take online classes at home until my college allowed students to go back. I was studying at home for more than two months last year.  

**Q: We want to focus on the attention problem when taking online classes. How is your attention during online class? Or how long can you concentrate on it?**  
A: Laziness is human nature. Online classes lack a sense of atmosphere compared with offline classes, and this learning atmosphere will improve the concentration of class attention. The angle of the camera is very limited, so if students do not have very strict self-discipline, his/her mind will unconsciously wander. For me, I will play with my mobile phone, eat, chat and so on. Generally, it is difficult to concentrate in the last half hour of a two-hour class.  

**Q: What factors distract you? Are you affected by these frequently?**  
A: I will be distracted when the speaker's teaching content and methods are not attractive to me. If the class content is boring, even some people doing stretches will attract my attention. Another point is the noise. These sounds may come from tractors, motorcycles galloping on the road, students wiping their noses, etc. I suffer from these problems from time to time.  

**Q: Are you less likely to focus on your learning when you are online? What do you think are the reasons behind it?**  
A: 100%. I think one of the reasons is self-control. The second reason is the noise and visual environment, such as when turning on the camera is not compulsory. The third reason lies in the learning content. The fourth reason is the teaching method used by teachers.  

**Q: When you realize that you are wandering, what methods do you take to concentrate on the learning stuff?**  
A: I don’t like to force myself. Let it be.  

**Q: Now let’s talk about the situation after class. What factors will affect your attention when you study independently in your spare time?**  
A: I will be influenced by the learning atmosphere. I will push myself to study if other people are studying, like in the library. I will also be affected by the difficulty of learning. If I find the content is difficult to understand, I will lose confidence. And I will be influenced by my mobile phone.  

**Q: Have you ever used any software to help you? What kind of function do you need most?**  
A: No, I haven’t. I need all the entertainment and chat and social media apps on my mobile phone to be locked during study time.  

**Participant I  -（Male, interaction design）**

**What difficulties have you encountered in e-learning?**
It is difficult for me to concentrate in the process of e-learning, resulting in low learning efficiency. In addition, I think the difficulty of the courses is another factor. If the course is too difficult, I may be distracted or browse other irrelevant web pages.

**How did you solve this difficulty?**
I will go to places that make it easier for me to focus, such as cafes or libraries if I can not concentrate. I will spend much time previewing the lectures and tutorials in libraries.

**Why can this solution help you solve the difficulty?**
Because in these places, there are many people who are specialized in learning. With the influence of them, I can also concentrate on learning. And if I am more familiar with the contents of lectures, I might not feel difficult about the courses.

**What software have you used that can give you a similar feeling?**
Not yet. In my opinion, there may be some live broadcast of learning on some Internet platform, but I think watching live broadcasts can not provide me with a good learning atmosphere.

**If there is an online self-study room, you and others need to turn on the camera to supervise each other's study, would you be willing to use such a self-study room?**
I think I'll consider it, but I may play with my mobile phone or browse irrelevant web pages in the process of learning, which may reduce my learning efficiency. If the software mentioned above can prevent me from doing things other than concentrating on my study, I think I will be interested.


**Participant J - (Female, major in Information Technology)**  

**1. Can you briefly introduce your experience of online learning?**  
I feel not good about online learning.  Compared with offline learning, online learning lacks learning and social environment.  Additionally, online learning changes some learning modes, especially practical and tutorial.  Not being able to discuss issues face to face will slow down the progress of some tasks.  

**2. Do you have problems with concentration in online learning?**  
Yes.  The problems with concentration have less impact during class because I may be distracted in class.  However, self-study at home is not as effective as the library, and it is difficult to keep the state of learning.  This is because as I see others learning in the library will give me a feeling of urging myself.  

**3. Do you have any feasible solution or ideas for the problem?**  
During the preparation for the exam, I will uninstall some social media apps and use some tools such as Forest to help me concentrate on the study.  

**4. What are the main factors that will distract you from studying? **  
Sometimes, homework or some learning content is too difficult to solve and makes me feel evasive.  In addition, playing with my smartphone will relax me.  Hence, I often choose to play with my mobile phone.  


**Participant K - ( Male, landscape design, melbourne university)**  

**Question 1: Can I say if someone online can supervise you, the situation may be improved?**  
Answer: You are right. If the teacher forces me to turn on the camera, or someone keeps reminding me, I think I will not be so easily distracted.  

**Question 2: I see, maybe you need a virtual robot that can monitor you on the screen and remind you.**
Answer: Yes... It would be great to be able to do this.  

**Question 3: So if there is an online learning aid software, what function do you hope to have?**  
Answer: I hope I can study with my friends and supervise each other.  

**Question 4: Sounds great. Why do you want to learn online with your friends?**  
Answer: I am now in China and my friends are in Australia. I haven't seen them for a long time, and I miss the time I studied with them. . And I feel more efficient when we study together.  

**Question 5: It is indeed a good idea to study together. You can also get their response faster.**  
Answer: Yes, this is very important to me. And when studying together, friends can also supervise me, so that I am not so easily distracted.  

**Question 6: If you make such a software so that you can learn together, what functions do you want it to have?**  
Answer: I hope to have a video function so that we can see each other. We can learn together and supervise each other.  


**Participant L: Male, Bachelor of Software Engineering **

**Q1: Are you studying online or on campus and what made you pick this mode?**

I’m studying online these days and the reason for that is going back a year ago, the campus was closed due to QLD COVID-19 restriction. Therefore, the school recommended students stay at home for safety and study online for the program. Even now, the school also asks students to stay at home based on the QLD government’s announcement.

**Q2: What do you think of the quality of studying online and are there any difficulties you encounter when you’re studying online?**

I think the quality is fine since I can learn new content but offline should be better. One of the difficulties I encountered during the period of online study was that I could only see the tutor talking and couldn’t have the students participating in the class. Therefore, I don’t feel like we’re a class and people can’t discuss contents right at the time and so the quality is not as good as offline learning. Also, they're often some students who forget to mute themselves and disrupt the class while the others are learning. These kinds of issues increase the difficulty for us to concentrate on learning new content.

**Q3: What kind of software or platform do you use for learning?**

I normally use Zoom, Teams, discord, and slack since all of these are the formal tools for UQ teaching staff to use.

**Q4: What suggestions do you have in your mind to solve the issues you mentioned before?**

I think the solution right now that could solve the concentration issue is to mute all the students during teaching and ask the students to turn on their camera and mic to participate in the activities.

**Q5: Do you think that you could concentrate on the learning and increase your learning quality after solving those issues?**

Yes, after solving all those issues, I can focus on learning new course contents and not be disrupted by others. Hence, the students could participate in the class and the quality should increase as well.



