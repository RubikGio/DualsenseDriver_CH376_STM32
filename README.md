# DualsenseDriver CH376 STM32

Questo è progetto che ho portato avanti per la mia università e necessitavo che un controller dualsense comunicasse con una STM32 ma avendo una STM32F3 Discovery non presente porte USB OTG per cui ho dovuto optare per un chip che svolgesse il lavoro di Host (come un PC). 

Questo lavoro è stato possibile anche grazie alle informazioni di un utente di Github **nondebug** e la sua repo **dualsense** di seguito il link alla repo: "https://github.com/nondebug/dualsense".

# Funzionalità implementate 
Il mio obiettivo era quello di implementare funzionalità semplici quali l'accesso ai LED del controller e quindi scrivere un OUTPUT Report e ricevere dal controller tutti gli INPUT Report. 
