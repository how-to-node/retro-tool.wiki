## Server side events

- **connection:accepted**
  - When: User has successfully logged in
  - What:
    - ```name```: *String* Retro's name
    - ```owner```: *String* Retro creator's username
    - ```participants```: *Array* List of guests usernames
    - ```status```: *String* Current status of the retro. Could be one of these:
      - ```adding-items```
      - ```voting```
      - ```adding-actions-to-take```
      - ```closed```
    - ```items```: *Object* Contains all items
    - ```items.positives```: *Array* List of positive items
    - ```items.positives[].id```: *Number* Item's id
    - ```items.positives[].author```: *String* Item author's username
    - ```items.positives[].description```: *String* Item's content
    - ```items.positives[].sign```: *String* Could be one of these:
      - ```positive```
      - ```negative```
    - ```items.negatives```: *Array* List of negative items
    - ```items.negatives[].id```: *Number* Item's id
    - ```items.negatives[].author```: *String* Item author's username
    - ```items.negatives[].description```: *String* Item's content
    - ```items.negatives[].sign```: *String* Could be one of these:
      - ```positive```
      - ```negative```

- **connection:refused**
  - When: Guest can't join the retro
  - What: *String* Error message

- **user:joined**
  - When: Another user has joined the room
  - What: *String* Joining guest's username

- **user:left**
  - When: Another user has left the room
  - What: *String* Leaving guest's username

- **item:added**
  - When: Someone has added a new item to the retro
  - What: 
    - ```id```: *Number* Item's id
    - ```author```: *String* Item author's username
    - ```description```: *String* Item's content
    - ```sign```: *String* Could be one of these:
      - ```positive```
      - ```negative```

- **item:removed**
  - When: Someone has removed an item
  - What: *Number* item's id

## Client side events

- **join:retro**
  - When: Client wants to join specified retro room
  - What: *String* Room name

- **item:add**
  - When: Guest wants to add an item to the retro
  - What:
    - ```description```: *String* Item's content
    - ```sign```: *String* Could be one of these:
      - ```positive```
      - ```negative```

- **item:remove**
  - When: Guest wants to remove an item
  - What: *Number* Item's id