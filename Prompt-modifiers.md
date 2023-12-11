## Modifiers
### General
(The more general modifiers)
* `/extra/`. Inserts adjectives/description alongside the TFs (e.g. "big, strong"). The results are based on the selected gender(change), so no need to pair this one with any of the gender modifiers.
* `/trigger/`. Inserts a trigger.
* `/noFate`. Disables appending a random duration/fate to a prompt.
* `<x>`. Disables mental/world changes and speech changes.  
━━
* `/n/`. Inserts a random number between 2-20 in text (e.g. "twenty").
* `/color/`. Inserts a random color (e.g. "red").
* `/size/`. Inserts a random size (e.g. "small", "huge").
* `/big/`. Only inserts a random big size (e.g. "big", "gigantic").
* `/person/`. Inserts a random person (e.g. "your best friend").
* `/Tword/`. Inserts a trigger word (e.g. "change").  
━━
* `<anthro>`. Tells the generator to insert "anthro" into the /extra/. (the correct usage: "/extra/<anthro>").
* `/FeralAnthro/`. Inserts either "feral", "anthro" or nothing. The feral and nothing options include /gender/, and the anthro option includes /extra/, so no need to include those modifiers when using /FeralAnthro/.
* `/anthro/`. Inserts either "anthro" or nothing. The anthro option includes /extra/, and the nothing option includes /gender/, so no need to include those modifiers when using /anthro/.  
━━
* `/sens/`. Inserts a sensation (e.g. "Your body starts tingling").
* `/sensL/`. Inserts a sensation with lowercase (e.g. "your body starts tingling").
* `<n>`. Inserts a double linebreak ("\n\n").
* `up(x)`. Capitalizes the first word in x, used on other modifiers that give lowercase results (e.g. "up(/bodymod/)").
### Categories
(Affected by the selected gender)
* `/any/`. Inserts a random transformation from the selected category.
* `/anyU/`. Inserts a random transformation from the selected category, with the first word capitalized.
* `/animal/`. Inserts a random animal.
* `/repeatAnimal/`. Inserts the same animal that was last put in.
* `/pet/`. Inserts a random pet animal.
* `/farm/`. Inserts a random farm animal.
* `/creature/`. Inserts a random creature/monster.
* `/alien/`. Inserts a random alien.
* `/mod/`. Inserts a random animal/creature/monster.
* `/inanimate/`. Inserts a random inanimate TF.
* `/bodymod/`. Inserts a random bodymod TF.
* `/pokemon/`. Inserts a random Pokémon.
* `/character/`. Inserts a random character.
* `/repeatCharacter/`. Inserts the same character that was last put in.
* `/food/`. Inserts a random food TF.
* `/bimbo/`. Inserts "bimbo" (default), "futa bimbo" (FUTA) and "bimboi" (male/FTM).
### Gender  
(Based on the selected gender, all will result in "", if TG is disabled)
* `/gender/`. Inserts the selected gender ("female", "male", "futa").
* `/genderver1/`. Inserts text in the format of: "a female/male/futa version of ".
* `/genderver2/`. Inserts text in the format of: "girl/boy".
* `/revgender/`. Inserts the opposite gender (if female is selected, it will return "male").
* `/exclgenderX(Y)/`. Inserts a gender change X (number 1-2, like in genderver1), only if the selected gender change is not Y (MTF, FTM, FUTA).
* `/futa/`. Inserts text in the format of: "a futa version of ", if futa is selected.
* `/extraFix/`. Will remove "female", "male" and "futa" from the resulting value from /extra/.
### Speed
* `/t/`. Inserts a random transformation speed (e.g. "slowly", "instantly").
* `/ts/`. Inserts a random transformation speed, but with no "instantly" (e.g. "slowly", "rapidly").
* `/ti/`. Inserts a random fast transformation speed (e.g. "rapidly", "instantly").  
━━
* `/slowly/`. Replaces /t/, /ts/ and /ti/ with "slowly", if present.
* `/rapid/`. Replaces /t/, /ts/ and /ti/ with "rapidly", if present.
* `/instant/`. Replaces /t/, /ts/ and /ti/ with "instantly", if present.
* `/suddenly/`. Replaces /t/, /ts/ and /ti/ with "suddenly", if present.
* `/permanent/`. Replaces /t/, /ts/ and /ti/ with "permanently", if present.
### To be used with arrays
* `<1>`. Inserts the result of the last value from $[1].
* `<8>`. Inserts the value of the selected key in $[8].
* `<8k>`. Inserts the key of the selected key in $[8].
***
## Arrays  
### Array of type $[]
This is the general array (cannot be nested).

1. Picks and uses a random value out of this n-length array.  
`$[1,"value1",...,"valueN"]`
2. Picks and puts a gendered result, (auto-adds the /extraFix/ modifier).  
`$[2,"female option","male option"]` or `$[2,"female option","male option","futa option"]`
3. Gives a sound (has to end with "-ing", e.g. "mooing").  
`$[3,""]`
4. Is used alongside $[2], puts appropriate gender description/result (e.g. <female> = "you grow a big udder").  
`$[4,"female option","male option","futa option"]`
5. If TG is enabled, it'll put TG changes to unconventional TFs (e.g. You grow 10 years older <"and turn female">).  
`$[5,"pretext","female option","male option","futa option","posttext"]`
6. Gives a custom mental/world change.  
`$[6,""]`
7. --removed--
8. Picks a random item out of the array, each value has a key and value, key is placed where the array is, value where <8> is.  
`$[8,"key1:value1",...,"keyN:valueN"]`
9. If TG is enabled, and it matches with the selected genderchange here (MTF, FTM, FUTA), then print out value, otherwise print other value (optional).  
`$[9,"genderchange","value"]` or `$[9,"genderchange","value","other value"]`

### Array of type #{}
This is the secondary array, mostly used for puting into the general array (cannot be nested within itself).
1. Picks and uses a random value out of this n-length array. Same as in $[1].  
`#{1,"value1",...,"valueN"}`
2. Picks and puts a gendered result, (auto-adds the /extraFix/ modifier). Same as $[2] (but no futa option).  
`#{2,"female option","male option"}`