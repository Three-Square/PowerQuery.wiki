# Welcome to the PowerQuery wiki!
I'm not really sure how github or the wiki works, but I'll  just start.....


# Extraction of number (or text) from a column with both text and number 

https://eriksvensen.wordpress.com/2018/03/06/extraction-of-number-or-text-from-a-column-with-both-text-and-number-powerquery-powerbi/

= Table.AddColumn(#"previous command", "Column Name", each **Text.Select([#"PO#"], {"0".."9"})**) 

= Table.AddColumn(Source, “Housenumber”, each Text.Select([Street], {“0”..”9″}))

= Table.AddColumn(#”Added Custom”, “Zip Code”, each Text.Select([Zip], {“0”..”9″}))


