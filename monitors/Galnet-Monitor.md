# Galnet Monitor

The Galnet monitor obtains articles from the Galnet feed and stores them for you to read at your leisure.  It polls Galnet periodically, to ensure that the data is up-to-date, and raises events whenever new articles are found.

The Galnet monitor only picks up galaxy-wide news; system-local news is unavailable at this time.  It also discards PowerPlay news, as this is a template and contains no useful information.

## Configuring the Galnet Monitor

The material monitor configuration is available in an EDDI tab.  It provides the ability for you to select the language in which Galnet articles are obtained (currently English, French and German).

## Galnet News Categories

The Galnet monitor puts news items in to one of the following categories:

  - Conflict Report
  - Democracy Report
  - Economic Report
  - Expansion Report
  - Health Report
  - Security Report
  - Community Goal
  - Starport Status Update
  - Article

## Speech responder templates using the Galnet Monitor

### Galnet latest news
This report will read the latest unread news article in a given category, and mark it as read

### Galnet news published
This report will tell you that new Galnet news is available

### Galnet news
This report will read a particular news item

### Galnet oldest news
This report will read the oldest unread news article in a given category, and mark it as read

### Galnet unread report
This report will provide information on the number of unread articles in a given category

## VoiceAttack scripts using the Galnet Monitor
The default EDDI VoiceAttack profile allows you to use the following commands:

### Is there any news?
This command triggers the "Galnet unread report" as described in the speech responder section above, checking for unread news of the type "Article".

### Mark [all; community goal; conflict; democracy; economy; economic; expansion; health; security; starport; starport status; starport status update;] [articles; news; reports;] as read
This command triggers the "Galnet mark read" command, marking all articles of the category of your choosing as read (or marks all articles as read if no category is specified).

### Read the latest community goal [news;]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Community Goal".

### Read the latest conflict [news;report]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Conflict Report".

### Read the latest democracy [news;report]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Democracy Report".

### Read the latest economy [news;report]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Economic Report".

### Read the latest expansion [news;report]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Expansion Report".

### Read the latest health [news;report]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Health Report".

### Read the latest news
This command triggers the "Galnet news report" as described in the speech responder section above, reading the latest news item with category "Article" that is unread.

### Read the latest security [news;report]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Security Report".

### Read the latest starport status [news;report]
This command triggers the "Galnet latest news" as described in the speech responder section above, reading the latest news item with category "Starport Status Update".

### Read the [next;oldest] community goal [news;]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Community Goal".

### Read the [next;oldest] conflict [news;report]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Conflict Report".

### Read the [next;oldest] democracy [news;report]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Democracy Report".

### Read the [next;oldest] economy [news;report]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Economic Report".

### Read the [next;oldest] expansion [news;report]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Expansion Report".

### Read the [next;oldest] health [news;report]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Health Report".

### Read the [next;oldest] security [news;report]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Security Report".

### Read the [next;oldest] starport status [news;report]
This command triggers the "Galnet oldest news" as described in the speech responder section above, reading the latest news item with category "Starport Status Update".

## Events generated by the Galnet Monitor
The Galnet Monitor generates a single event as listed below.  Details on the values provided by this event can be found in the speech responder by clicking the "Variables" button when editing the event.

### Galnet news published
This event contains a list of all new Galnet news since the previous poll.  It is triggered whenever this information is obtained from the Galnet feed.
