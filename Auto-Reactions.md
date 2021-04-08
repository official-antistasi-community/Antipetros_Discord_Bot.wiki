# Auto-Reactions


## Add Auto-Reaction

### React on Word


```css
@AntiPetros add_word_reaction_instruction [name of instruction] [word to react to] "[exceptions]" [emojis]
```

#### Parameters

> * __**name of instruction**__ = A name to identifiy the instruction in the future (*Wrap in `"` if the name contains spaces, but a name without spaces is better*)
> * __**word to react to**__ = A word or words to react to. The bot will react case-INsensitive. (*Wrap in `"` if contains spaces*)
> * __**exceptions**__ = Exceptions are always wrapped in `"` and are a semi-colon `;` seperated list of `type`,`id` seperated by an colon (*See [Possible Exception types](#Possible-Exception-types)*).
> * __**emojis**__ = The emojis to add to when triggered. You can do up to 20 emojis (*Discord reaction limit*). Seperate the emojis by a single space. The reactions will be added in the order they are in here.

##### Possible Exception types

> - `user`
>    --> do not trigger on message from the user with that id
>
> - `category`
>    --> do not trigger in channels with that category id, example `DEVELOPMENT CORNER` is an category
>
> - `channel`
>    --> do not trigger in channels with that id
>
> - `role`
>     --> do not trigger for messages from users with that role.

#### EXAMPLE

> ```css
> @AntiPetros add_word_reaction_instruction test_instruction antistasi "user,576522029470056450 ; channel,645930607683174401 ; category,820274917136269322 ; role,684643722335485999 ; role,509812769944502292 ; user,346595708180103170" 🤮 👍
> ```
>
> This example would react with 🤮 and 👍 (in that order) to any mention of `antistasi`(case insensitive)
>
> #### The example above would not trigger for:
>
> 1. me as a user (my id is `576522029470056450`)
> 2. in bot-testing (its id is `645930607683174401`)
> 3. any channel in PR Lounge (its id is `820274917136269322`)
> 4. Any user that has the art team role (role id is `684643722335485999`)
> 5. Any user that has the Dev Team Lead (role role id is `509812769944502292`)
> 6. also not for Bob Murphy (member id is `346595708180103170`)


---

### React on every Message in Channel


```css
@AntiPetros @AntiPetros add_channel_reaction_instruction [name of instruction] [channel id] [emojis]
```

#### Parameters

> * __**name of instruction**__ = A name to identifiy the instruction in the future (*Wrap in `"` if the name contains spaces, but a name without spaces is better*)
> * __**channel id**__ = Id of the channel, you want this applied to (*You can also use channel name, but this can be unpredictable and may add the instruction to a wrong channel*)
> * __**emojis**__ = The emojis to add to when triggered. You can do up to 20 emojis (*Discord reaction limit*). Seperate the emojis by a single space. The reactions will be added in the order they are in here.


---

---

## Remove Auto-Reaction

### Remove Auto-Reaction Instruction

```css
@AntiPetros remove_reaction_instruction [the name of the Instruction you want to remove]
```

#### Parameters

> * __**the name of the Instruction you want to remove**__ = The name you have given the Instruction when it was created (*Query all instructions with `@AntiPetros list_all_reaction_instructions`*)


---

---


## Other Auto-Reaction Commands

### Add new Exeptions to existing Auto-Reaction Instructions

```css
@AntiPetros add_exception_to_word_reaction_instruction [the name of the Instruction you want to modify] [type of exception] [id]
```

#### Parameters

> * __**the name of the Instruction you want to modify**__ = The name you have given the Instruction when it was created (*Query all instructions with `@AntiPetros list_all_reaction_instructions`*)
> * __**type of exception**__ = see [Possible Exception types](#Possible-Exception-types)
> * __**id**__ = the id of the thing you want to except.


#### Example

```css
@AntiPetros add_exception_to_word_reaction_instruction test_instruction user 576522029470056450
```

> This would except me from the reaction as my id is `576522029470056450`.


### List all active Auto-Reaction Instructions

```css
@AntiPetros list_all_reaction_instructions
```

> Shows all info for all current active Instructions