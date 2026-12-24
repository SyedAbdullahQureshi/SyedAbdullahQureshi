# Syed Abdullah Qureshi

I build tools that make software decisions easier to inspect. My projects cover network policy, application security and the interfaces people use to understand them.

**Python** · **Java** · **JavaScript** · **SQL** · **Flutter**

## Featured projects

### [Portfolio Docker Stack](https://github.com/SyedAbdullahQureshi/Portfolio-Docker-Stack)

What happens when one of three apps goes offline? I packaged Campus Connect, QueryGuard and Firewall Analyzer with Docker Compose and built a dashboard that checks each service every five seconds. In a recovery drill, I stopped Campus Connect and verified that the other two apps stayed available.

[Run the stack](https://github.com/SyedAbdullahQureshi/Portfolio-Docker-Stack#quick-start) · [See the drill results](https://github.com/SyedAbdullahQureshi/Portfolio-Docker-Stack/blob/main/verification.txt) · [Read the monitor code](https://github.com/SyedAbdullahQureshi/Portfolio-Docker-Stack/blob/main/monitor/watch.py)

### Which firewall rule wins?

[![Firewall audit console showing findings for an ordered policy](https://raw.githubusercontent.com/SyedAbdullahQureshi/Firewall-Rule-Analysis-System./main/docs/screenshots/03_loaded_findings.png)](https://github.com/SyedAbdullahQureshi/Firewall-Rule-Analysis-System.)

In the [sample policy](https://github.com/SyedAbdullahQureshi/Firewall-Rule-Analysis-System./blob/main/sample_policy.csv), rule 3 denies a database connection. Rule 1 already allows every packet that could reach it. I built the **[Firewall Rule Analysis System](https://github.com/SyedAbdullahQureshi/Firewall-Rule-Analysis-System.)** to show how rule order changes the outcome.

[Explore the engine](https://github.com/SyedAbdullahQureshi/Firewall-Rule-Analysis-System./blob/main/firewall_rules/engine.py) · [Read the acceptance tests](https://github.com/SyedAbdullahQureshi/Firewall-Rule-Analysis-System./blob/main/tests/test_acceptance.py) · [See the limits of the model](https://github.com/SyedAbdullahQureshi/Firewall-Rule-Analysis-System./blob/main/docs/LIMITATIONS.md)

### Applications and security tools

| Project | What to try | Built with |
| --- | --- | --- |
| [Campus Connect](https://github.com/SyedAbdullahQureshi/Campus-Connect) | Follow a student from signing in to joining an event and messaging faculty. | Express, MySQL, Socket.IO |
| [SecureLab Nexus](https://github.com/SyedAbdullahQureshi/SecureLab-Nexus) | Encrypt a sample file and check how the audit log records activity. | Python, Tkinter, AES-GCM |
| [QueryGuard](https://github.com/SyedAbdullahQureshi/QUERYGUARD_AI-Powered-Web-Attack-Detector) | Follow a sample request from feature extraction to a threat report. | Flask, scikit-learn, SQLite |
| [Smart Banking](https://github.com/SyedAbdullahQureshi/SmartBankingSystem-Java) | Compare the console and Swing interfaces to the same account service. | Java, Swing |

## Team projects and practice

My [Java ATM simulator](https://github.com/SyedAbdullahQureshi/ATM-System-Java) tests how rejected withdrawals affect balances and transaction history.

I worked on the frontend of [TrackFit](https://github.com/Abdullah-819/Fitness-App-Flutter), an Android step tracker built with Flutter. My [algorithm roadmap](https://github.com/SyedAbdullahQureshi/DSA-Patterns-Roadmap) groups practice problems by the pattern used to solve them.
