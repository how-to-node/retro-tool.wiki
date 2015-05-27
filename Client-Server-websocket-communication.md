## Server Side events
- ```connection:accepted```
  - When: User has successfully logged in
  - What:
    - ```name```
    - ```owner```
    - ```participants```
    - ```status```
    - ```items```
    - ```items.positives```
    - ```items.positives[].author```
    - ```items.positives[].description```
    - ```items.positives[].sign```
    - ```items.negatives```    
    - ```items.negatives[].author```
    - ```items.negatives[].description```
    - ```items.negatives[].sign```

- ```user:joined```
  - When: Another user has joined the room
  - What: Username (*String*)

- ```user:left```
  - When: Another user has left the room
  - What: Username (*String*)

- ```item:added```
  - When: Someone has added a new item to the retro
  - What: 
    - ```author``` *String* Item author's username
    - ```description``` *String* Item content
    - ```sign``` *String* Could be one of these:
      - ```positive```
      - ```negative```

