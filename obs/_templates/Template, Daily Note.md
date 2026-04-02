---
type: daily
created: <% tp.file.creation_date() %>
tags: [daily]
---

# <% moment(tp.file.title,'YYYY-MM-DD').format("dddd, MMMM DD, YYYY") %>

<< [[01-Dailies/<% tp.date.now("YYYY", -1) %>/<% tp.date.now("MM", -1) %>-<% tp.date.now("MMMM", -1) %>/<% tp.date.now("YYYY-MM-DD-dddd", -1) %>|Yesterday]] | [[01-Dailies/<% tp.date.now("YYYY", 1) %>/<% tp.date.now("MM", 1) %>-<% tp.date.now("MMMM", 1) %>/<% tp.date.now("YYYY-MM-DD-dddd", 1) %>|Tomorrow]] >>

---

## 🌅 Morning Focus

- Today's intention:
    
- Top 3 priorities:
    
- Quick gratitude:
    

---

## 👨‍💼 Management Dashboard

## Team Updates & Tasks

-  Review code submissions
    
-  Sprint planning
    
-  1:1s or team stand-ups
    
- Stakeholder communications:
    
    -  Nitin
		<% tp.file.cursor() %><%* app.workspace.activeLeaf.view.editor?.focus(); %>
        
        
        

## Blockers & Risks

- [ ]
    

## Key Decisions & Meetings

- [ ]
    

---

## 🏡 Family Log

## With Kids

-  Schoolwork/activity update:
    
-  One fun thing to do together:
    
-  Evening reflection or highlight:
    

---

## 🧘 Personal Well-being

- Sleep quality last night:
    
- Physical activity:
    
- Book/movie/music notes:
    

---

## 📥 Inbox / Backlog

- ![[TimeLine/<% tp.date.now("YYYY", -1) %>/<% tp.date.now("MM-MMMM", -1) %>/<% tp.date.now("YYYY-MM-DD-dddd", -1) %>#BackLog]]
    

---

## 📝 Daily Notes

    

---

## 📓 Notes Created Today

text

`LIST FROM "" WHERE file.cday = date("<%tp.date.now("YYYY-MM-DD")%>") SORT file.ctime asc`

## 🕑 Notes Last Touched Today

text

`LIST FROM "" WHERE file.mday = date("<%tp.date.now("YYYY-MM-DD")%>") SORT file.mtime asc`

---

## 🎯 Tomorrow's Prep

-  Follow-ups & reminders
    
-  Personal and family items to carry forward
    
-  Team or project-specific action points
    

---