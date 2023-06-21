## A unused function put to use


Some questions you may ask is "For some reason when I do a Hard song it says Im playing on "Easy" Is there a way to fix this?".

### Step 1

- you go to script/InfoCard.lua and find:
```lua
function checkDifficulty()
    -- not needed really, but cool
    if difficulty == 2 then
        return '';
    elseif difficulty == 1 then
        return '';
    else
        return '';
    end
```
### Step 2

- Add in ` if difficulty == 2 then return 'Normal';` *DO NOT COPY* Just replace it to `Normal`
- For this second one `elseif difficulty == 1 then return 'Hard';` *DO NOT COPY* Just replace it to `Hard`
- Finally, add `else return 'Easy';` *DO NOT COPY* Just replace it to `Easy`

NOTE: I think this should work, if not then report on here