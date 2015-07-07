Welcome to the EDW_intern wiki!
This project is intended to use NLP to find the grad or stage number in physician's or pathology notes from hospital information system. 

# Basic Work flow:
## pass1. 
Find keyword stage/grade in paragraph -> if yes then go find if number exists -> if it does exists then pass1 done. 
## pass2. 
Find keyword for organs i paragraph -> if yes then go find if cancer is in that as well -> if yes record organ and done. 
## pass3. 
Match pass1 and pass2. 

## More stuff can be found in our code. 
It gets a little bit more complicated than that, but above is the basic workflow. We dont just use paragraphs -- we used line number, used actual word position, combined line number with word position, used surrounding text etc. 

## The input file format should be a csv file 
Column format: 
> Patient_id|"First_diagnosis_date"|"Physician_note_date"|"Physician_note"|"Pathology_note_date"|"Pathology_note"	
There can be line breaks etc in those notes. 