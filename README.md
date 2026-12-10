# Regole di Zia Giuly

Questa cartella contiene un solo file che conta: `regole.zgr`.

È il file firmato delle regole che l'app Zia Giuly scarica al massimo una volta al giorno. Contiene l'archivio dei
numeri ufficiali delle banche, il modello che riconosce i messaggi di truffa e le impronte (non i numeri in chiaro)
di numeri e siti segnalati. Non contiene dati di persone.

L'app accetta il file solo se la firma è giusta: un file cambiato anche di un carattere viene rifiutato e restano
le regole di prima. La chiave che firma non è in questa cartella.
