JERICHO VOTING - WEIGHTED GOVERNANCE DRAFT 2026-10-06

1. Who votes:
Active Watch Command ranks, specialists, leaders and registered Equerrys. Bots,
Reserves and Interred Brother are excluded. Bladeguard without the Watch Command
role may vote only on promotions to Bladeguard, including when they retain older
rank roles. They do not gain poll creation or deletion permissions.
Eligibility and weights are frozen when the poll opens. Existing polls retain
their original rules and electorate snapshots.

2. Destination and turnout:
The command requires the destination Discord role and subject member. Each specialist formation
is a separate voting group; battle-line comprises Sergeant through Watch Master
fortress-wide. Dreadnoughts use their own voting group.
60% of the eligible destination group must vote. Turnout is displayed as a
percentage and counts people, never vote weights. Outside ballots cannot meet
destination turnout. An empty required group blocks creation.
For Bladeguard promotions, the destination group includes active eligible
Bladeguard and blades officers, excluding the subject. Round the required
headcount up: seven eligible destination voters require five ballots from that
group. Ordinary Bladeguard promotions do not require a separate High Command quorum.

3. Ballot weights (configurable starting values):
Bladeguard: 0.75
Sergeant / specialist: 1.00
Veteran Sergeant: 1.15
Lieutenant / Equerry: 1.30
Captain / cadre leader: 1.50
Watch Master: 1.75
Use the highest applicable tier, not the sum of retained rank roles.
Restricted Bladeguard voters always use the Bladeguard tier with no High Command
bonus, regardless of retained roles. Their destination-adjusted weight is 1.50,
below First Blade (2.00), registered High Blade Equerry (3.10), and Blade Master (3.50).
First Blade uses the specialist tier; Honored Dreadnought uses the Lieutenant
tier; Venerable Dreadnought uses the leader tier.
High Command (Captains, leaders, Equerrys and Watch Master) adds 0.25.
Then multiply by 2 if the voter belongs to the destination group.
The multiplier gives greater influence, not guaranteed destination control.

4. Passing and revotes:
80% of the total yes+nay ballot weight must be yes. No abstain option.
Missing required turnout requires a revote. Results below 80% fail; results at
or above 80% pass.

5. Recusal:
Every poll requires a subject member. They cannot vote and are removed from
all applicable turnout denominators.

6. High Command appointments:
Captain, cadre leader, Equerry and Watch Master appointments require both the
destination group and current High Command independently to meet 60% turnout.
A person belonging to both contributes to both turnout percentages but casts
only one weighted ballot. The passing threshold remains 80% weighted yes.

7. Equerry confirmation:
For an Equerry appointment, select the destination's ordinary specialist role
and set equerry_appointment:true. No Equerry Discord role is required.
Current officeholders are explicitly registered by member ID and destination
in governance_poll.equerry_assignments. Passing a poll does not automatically
grant roles or register an Equerry; staff enact and record the appointment.

Vote identities and per-option totals stay hidden while the poll is open.
The final result shows aggregate ballot counts and weighted shares, not names
or separate destination/High Command approval splits.

8. Duration, reminders, and feedback:
New votes remain open for seven days by default. Existing votes retain their
original deadlines. The poll channel receives the same role pings as the opening
announcement 23 and 12 hours before the deadline. The bot checks every two
minutes; after downtime, it sends only the latest missed reminder while the vote
is still open. Existing polls created before reminders were added do not receive
these reminders.

A No vote is recorded immediately. The voter may optionally use the private
feedback button to send one reason to High Command while their No vote remains
in effect and the poll is open. Delivered feedback remains with High Command if
the voter later changes their vote. Feedback is not shown in public poll results.
The feedback message omits the voter's identity, but its timing or wording may
reveal it. Poll storage retains voter IDs and a submission marker for each voter
who sends feedback; markers are sorted by ID rather than submission time. It does
not store the feedback text. Someone monitoring storage changes can still infer
who submitted feedback, so restrict access to poll storage.

Set governance_poll.feedback_channel_id to a dedicated High Command-only
channel ID before enabling feedback. Verify Discord permissions for all roles
and members with access and ensure the bot can view and send messages there.
The bot rejects the poll channel and channels visible to @everyone; this check
does not verify that all other access is limited to High Command. Feedback is
not delivered until a suitable channel is configured. A failed delivery can be
retried, without affecting the vote.