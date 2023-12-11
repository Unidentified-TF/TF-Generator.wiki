## Arrays  
***
Array of type $[], this is the general array (cannot be nested).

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
---
Array of type #{}, this is the secondary array, mostly used for puting into the general array (cannot be nested within itself).
1. Picks and uses a random value out of this n-length array. Same as in $[1].  
`#{1,"value1",...,"valueN"}`
2. Picks and puts a gendered result, (auto-adds the /extraFix/ modifier). Same as $[2] (but no futa option).  
`#{2,"female option","male option"}`