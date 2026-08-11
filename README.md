# DualsenseDriver CH376 STM32

Questo è progetto che ho portato avanti per la mia università e necessitavo che un controller dualsense comunicasse con una STM32 ma avendo una STM32F3 Discovery non presente porte USB OTG per cui ho dovuto optare per un chip che svolgesse il lavoro di Host (come un PC). 

Questo lavoro è stato possibile anche grazie alle informazioni di un utente di Github "**nondebug**" e la sua repo "**dualsense**" di seguito il link alla repo: "https://github.com/nondebug/dualsense".

# Funzionalità implementate 
Il mio obiettivo era quello di implementare funzionalità semplici quali l'accesso ai LED del controller e quindi scrivere un OUTPUT Report e ricevere dal controller tutti gli INPUT Report. 

Nel file [ConfigCH376](ConfigCH376.png) sono riportatele configurazioni hardware seguite per configurare la SPI nel mio caso e nei seguenti datasheet [CH376](CH376.pdf) e [CH376DS2](CH376DS2.PDF) ho fatto riferimento a tutti i codici operativi che sono peraltro ben documentati.

# Per il futuro
Sarebbe interessanti poter scrivere un driver generico per il dualsense su una configurazione del genere, qualora qualcuno fosse interessato può scrivermi.

# Utilità 
È un buon progetto che permette anche ai neofiti di capire all'incirca com'è fatto un driver e uno stack USB considerando che questo viene scritto da zero anche se hardcoded per il dualsense.
