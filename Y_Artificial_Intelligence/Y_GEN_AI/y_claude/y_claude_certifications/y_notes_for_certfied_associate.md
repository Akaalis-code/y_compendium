# Some Vocabulary / Glossary / Corpus :
    - Knowledge base 
    - Context
    - AI Fluency framework

# 4 Points for quality ceiling for claude Session  : (Module 1)
    1) Entry point 
        - Chat (Once off quick requirement)
        - Project (Recurring work with stable context requirement) :
            -- Projects are persistent workspaces
            -- They hold 
                1) Standing instructions
                2) Knowledge base
                3) Conversation history 
        - Artifacts (Output needs deliverable that recipient will open and read)
        - Research mode (Requires deep multi source investigation or synthesis)
    2) Capability layer (What claude can do within that entry point) :
        - Four layer model 
            -- Memory Persists continuity:
                    - What the user has already done until now , relevant facts 
                      carry forward across sessions without re-entry.
            -- Skills define repeatable procedures:
                    - How the specific tasks should be executed consistently everytime.
                    - Skills live at Account level , not at any project level.
                    - Skills reduce variance , but they donot completely eliminate it.
                    - Third party Skills that you import from marketplace need trust evaluation first.
            -- Code execution verifies computations:
                    - When the result must be correct not merely plausible.
                    - This is different from claude code.
                    - It is a sandbox environment which claude chat UI uses in cloud 
                      (Not in your local system), it uses this in case it reuires to 
                      run a code to achieve the requested results. 
            -- Projects carry context:
                    - What background knowledge apply to this workstream.
                    - we can give the files needed or give some pretext that it can use.

    3) Model selection (Determines how well claude does it and at what cost and speed)
        - Right model selection helps to strike a balance by avoiding both 
          "Over engineering of routine work" and "Under resourcing the high stake work".
        - Available models as of 2026 DEC 
            Claude HAIKU :
                Routine, structured extraction or classification at volume
            Claude SONNET :
                Most professional drafting ,synthesis and analysis.
            Claude OPUS : 
                Complex judgment , High stakes output , ambiguous or multi layered inputs,
                where quality outranks speed.
            Claude Fable :
                This was a very high end model called MYTHOS added with guardrails relesased to public.
                As of DEC 2026 we need to buy credits seperate from already existing subscripion .
            Claude Mythos :
                This is the very high end model which is only available for certain selected organizations.

    4) Context managemnet (Above 3 determines where what how , This detrmines HOW LONG it can do well)
        - Every claude conversation has a finite working memory budget.
        - That budget runs down as the conversation grows 
        - Deliberate context mangement keeps session coherent through long and complex work .
        - 3 things you can do when responses get degraded or deviated.
            -- Start new session 
            -- Summarize previous session 
            -- Persist in memory 
            ? Later Study completely about claude code and UI `s memory management in complete.


    ## Summary of above 4 :

# Usage credits :
    - Claude uses two time based windows to keep track of usage credits,
      One is weekly usage limit and another is 5 hourly limit .
    Q)Generally my assumption was weekly limit should be an accumulation of all 5 hourly limits .
      For example if we have a limit "X credits" per 5 hours ,
      Then for a week the usage limit should be {[(24 hours * 7 days) / (5 hours)] * [x credits]},
      i.e. if 5 hours has X credits then a week should have 33.6 X .
    A)To clear the confusion original budget or limit is weekly one (usuall less than 33.6 X),
      this 5 hour session limit  X is how fast and in how frequent sessions you use it up .
      For an analogy ,It's like a bank credit card that lets you withdraw $500 a day,
      that doesn't mean you have $15,000 in credit limit per month .

# Prompting and Task execution : (Module 2)
    - Learn the five components
        -- Role :
            Who you want claude to be for this task .
            For example a financial analyst , editor , policy reviewer.
            It awnsers with the Vocabulary , depth and assumptions that role would have had.
        -- Context :
            The background , audience , situation , prior decisions , source material that claude 
            wouldnt have known unless you provide it .
        -- Task :
            Any work that claude has to do like summarize , compare , draft or 
            any other work stated unambiguously.
        -- Constraints :
            The boundaries , what to include and exclude , what to avoid al together .
            Constraints are how you keep output usable without heavy editing .
        -- Output format :
            The shape of the result , may it be table , JSON , list , EMAIl draft .
    - Learn to decompose complex work :
        The first response may not be exactly what you need ,
        the trick is not rewriting the entire prompt once again but observing what
        felt short and iteratively prompting for it .   
    - Learn to iterate on the component that failed.
    - Learn to match strategy to task type

    ?? Study and revisit about (Prompts and Task Execution -->> Checkpoint: diagnose the prompts)


# Evaluating and validating claudes output : (Module 3)
    - Output which was confidently given by AI could be either hallucinated or fabricated .
      SO its important to furher do checks and verifications before trusting the output .
        -- Discernment  : Is the skill of critically evaluating the output against 
                          requirements , sources and standards.
        -- Diligence    : Is deciding when the verification is require and taking 
                          responsibility for the result.   



