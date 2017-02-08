# About

DotD Raids Manager next gen (DRMng in short) is most advanced helper for Dawn of the Dragons browser game. All started with SRejects raid joining script, which gotten improved over time by many contributors. At this point, raids sharing was performed with a help of _pastebins_.

In the meantime, fork of aforementioned script was created. That fork was called _For The Good Of All_ and it was direct predecessor my first script for DotD game. Initial motivation for creating _Mutik's DotD Script_ was bad performance of JS code within FTGOA due to number of contributors and different coding styles.

In parallel second script came out - it was called _Raidcatcher_ (users used to call it RC). RC got very popular because of access to online raids database which users could import from without asking for fresh pastebins. RC had one peculiarity, some loved it, some hated it, which was submitting raids to online database before you could import raids of submitted size. Due to various problems (excluding sporadic technical ones) regarding that functionality, part of player base asked if Mutik's could also use online database. That's how script gotten online raids database functionality (based on RC implementation).

Around one year later, developers of RC stopped updating it's code base - catcher stopped "understanding" new raid links, also you wouldn't get such raids through importing feature anymore. Mutik's script became most popular script on kongregate platform and since then gotten many feature extensions like sidebar, UI themes, friend sharing, alliance chat, etc. 

Due to number of features implemented over forked code base and tediousness of adding new data each week, decision was made to write new raids helper from scratch. That's how DRMng come to live. The goal was to automate as many elements as possible. Now, DRMng doesn't use importing feature to get new raids, it uses sockets client connections to get new information in real time. All data, like new raids information, keywords, tiers - all are pushed by the server to clients if new version appears - without even restarting clients (not mentioning updates, which were necessary in old one).

DRMng is ongoing project with a lot of functionalities still left do code. But in time it should grow to be best raids manager for DotD ever made.