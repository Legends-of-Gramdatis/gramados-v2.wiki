# Gramados Starter Jobs - Dialogue Tree

- [385] p-1 - unavailable
  - Availability: **Before dialogue 623 has been seen**.
  - NPC: "Hello! Before I can register you for work, speak with your local guide and review the Starter Jobs available on Gramados Island. Once the guide directs you here, I'll be able to help you choose a position."

- [369] p0 - welcome
  - Availability: **After dialogue 623 has been seen**.
  - NPC: "Welcome to the Gramados Island Hiring Agency! We help newcomers get started as Royal Lumberjacks, Concrete Factory Workers, or Terracotta Factory Workers.
  Before we proceed, here's what you can do:
  1. You can take a tour of the starter worksites to get a feel for the jobs available here.
  2. If you've completed the tour and have an available Starter Job slot, you can ask me to register you for a position.
  3. If you currently have a job on this island and want to switch, you can choose to quit your job. Just remember, you can only quit after holding the job for at least 1 real-life day.

Gramados Island currently allows up to two Starter Jobs. Jobs held in other regions follow their own regional limits."
  - Player: "I'd like to take a tour of the worksites." -> [370]
    - [370] p1 - Tour of the Starter Worksites
      - NPC: "Great choice! Head to the Concrete Factory, the Terracotta Factory, and the Lumberjack's Worksite to check them out. Use the Dynmap if you need help finding a location. Once you've visited all three, come back here, and we'll get you started on your new career. Have fun exploring!"
  - Player: "I'm ready to get hired for a job." -> [371]
    - [371] p2 - Get Hired for a Job
      - NPC: "Now that you've seen what Gramados Island has to offer, you can choose one of the positions below. If you meet its requirements and still have an available Starter Job slot for this island, I'll register you immediately. Gramados Island currently allows up to two Starter Jobs."
      - Player: "I want to become a Gramados Royal Lumberjack." -> [59]
        - [59] Getting Hired (Lumberjack Gramados)
          - NPC: "Excellent choice! You're now registered as a Gramados Royal Lumberjack. You can begin working at the Royal Sawmill in Pinoros Forest."
      - Player: "I want to work at the Concrete Factory." -> [54]
        - [54] Getting Hired (Concrete Gramados)
          - NPC: "Great choice! You're now a Gramados Concrete Factory Worker. Head to the factory and get started."
      - Player: "I want to work at the Terracotta Factory." -> [61]
        - [61] Getting Hired (Gramados Terracotta)
          - NPC: "Hello @p, you are now a Gramados Terracotta Factory Worker. All related Wholesales have now been unlocked."
  - Player: "I want to quit my current job." -> [376]
    - [376] p3 - Quit Your Job
      - NPC: "So, you want to quit one of your current jobs? That's fine, but remember: you can only quit a job after working for at least 1 real-life day. Quitting will free one of your Starter Job slots on Gramados Island. Are you sure you want to proceed?"
      - Player: "No, I've changed my mind." -> [378]
        - [378] p3.2 - Cancel Quit Starter Job
          - NPC: "No problem! Let me know if there's anything else I can help with."
      - Player: "Yes, I want to quit my job." -> [446]
        - [446] p3.1 - Confirm Job Quitting
          - NPC: "What job do you wish to quit?  
(only possible if you have had that job for over 24h)"
          - Player: "I want to quit the Gramados Royal Lumberjack job." -> [441]
            - [441] Quitting (Gramados Lumberjack)
              - NPC: "@p, you have quit your job. You can now find another job if you wish so."
          - Player: "I want to quit Gramados Terracotta Factory" -> [445]
            - [445] Quitting (Gramados Terracotta)
              - NPC: "@p, you have quit your job. You can now find another job if you wish so."
          - Player: "I want to quit Gramados Concrete Factory" -> [436]
            - [436] Quitting (Gramados Concrete)
              - NPC: "@p, you have quit your job. You can now find another job if you wish so."
