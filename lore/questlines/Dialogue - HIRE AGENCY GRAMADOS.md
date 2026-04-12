# Gramados Starter Jobs - Dialogue Tree

- [385] p-1 - unavailable
  - NPC: "Hello there! It seems you're eager to learn about job opportunities, but I can't assist you just yet. If you're new to Gramados, I recommend visiting the Gramados Guide at the Town Hall first. He'll provide you with all the essential information to get started, including how to unlock discussions with hiring managers like me. Once you've spoken with him, feel free to return!"

- [369] p0 - welcome
  - NPC: "Welcome to the Gramados Island Hiring Agency! Here, we help newcomers get started with one of our starter jobs. Whether you're looking to chop wood, work with concrete, or craft terracotta, we've got something to suit your skills.  
  Before we proceed, here's what you can do:  
  1. You can take a tour of the starter worksites to get a feel for the jobs available here.
  2. If you've already completed the tour, you can ask me directly to get hired for one of the jobs-provided you don't already have one.
  3. If you currently have a job on this island and want to switch, you can choose to quit your job. Just remember, you can only quit after holding the job for at least 1 real-life day.

Also, keep in mind: you can only have one starter job per region. But you're free to take a different starter job on another island later."
  - Player: "I'd like to take a tour of the worksites." -> [370]
    - [370] p1 - Tour of the Starter Worksites
      - NPC: "Great choice! Head to the Concrete Factory, the Terracotta Factory, and the Lumberjack's Worksite to check them out. Use the Dynmap if you need help finding a location. Once you've visited all three, come back here, and we'll get you started on your new career. Have fun exploring!"
  - Player: "I'm ready to get hired for a job." -> [371]
    - [371] p2 - Get Hired for a Job
      - NPC: "Now that you've seen what Gramados has to offer, it's time to get you hired! Select one of the jobs below, and I'll assign it to you immediately. Remember, you can only pick one starter job on this island, but you're free to take a different starter job on another island later."
      - Player: "I want to be a Lumberjack." -> [59]
        - [59] Getting Hired (Lumberjack Gramados)
          - NPC: "Excellent choice! You're now a Gramados Lumberjack. You can start chopping trees right away at the worksite."
      - Player: "I want to work at the Concrete Factory." -> [54]
        - [54] Getting Hired (Concrete Gramados)
          - NPC: "Great choice! You're now a Gramados Concrete Factory Worker. Head to the factory and get started."
      - Player: "I want to work at the Terracotta Factory." -> [61]
        - [61] Getting Hired (Gramados Terracotta)
          - NPC: "Hello @p, you are now a Gramados Terracotta Factory Worker. All related Wholesales have now been unlocked."
  - Player: "I want to quit my current job." -> [376]
    - [376] p3 - Quit Your Job
      - NPC: "So, you want to quit your current job? That's fine, but remember: you can only quit a job after working for at least 1 real-life day. Quitting your job will allow you to pick another starter job on this island. Are you sure you want to proceed?"
      - Player: "No, I've changed my mind." -> [378]
        - [378] p3.2 - Cancel Quit Starter Job
          - NPC: "No problem! Let me know if there's anything else I can help with."
      - Player: "Yes, I want to quit my job." -> [446]
        - [446] p3.1 - Confirm Job Quitting
          - NPC: "What job do you wish to quit?  
(only possible if you have had that job for over 24h)"
          - Player: "I want to quit Gramados Lumberjack" -> [441]
            - [441] Quitting (Gramados Lumberjack)
              - NPC: "@p, you have quit your job. You can now find another job if you wish so."
          - Player: "I want to quit Gramados Terracotta Factory" -> [445]
            - [445] Quitting (Gramados Terracotta)
              - NPC: "@p, you have quit your job. You can now find another job if you wish so."
          - Player: "I want to quit Gramados Concrete Factory" -> [436]
            - [436] Quitting (Gramados Concrete)
              - NPC: "@p, you have quit your job. You can now find another job if you wish so."