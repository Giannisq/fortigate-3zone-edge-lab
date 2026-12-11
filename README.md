# 3-Zone Enterprise Edge Firewall Lab (FortiGate-VM64 & Alpine Linux)

Πρακτικό lab ασφάλειας δικτύου σε **VMware Workstation Pro** με υλοποίηση αρχιτεκτονικής τριών ζωνών (**WAN**, **LAN**, **DMZ**), έμφαση στη διαχείριση firewall policies, στο Source NAT (SNAT), στην καταγραφή logs στη μνήμη (`Memory`) και στον έλεγχο ενεργών sessions από το CLI.

## Αρχιτεκτονική & Δικτύωση

- **Firewall:** FortiGate-VM64 (v7.4.13) σε VMware Workstation Pro
- **Endpoints:** Δύο ελαφριά Alpine Linux VMs (`Alpine-LAN` και `Alpine-DMZ`) συνδεδεμένα σε ξεχωριστά VMware LAN segments ώστε όλη η διαζωνική κίνηση να περνά υποχρεωτικά από το FortiGate
- **Interfaces & Subnets:**
  - `port1` (WAN / NAT): Εξωτερική έξοδος προς Internet (IP WAN `192.168.82.128`, gateway `192.168.82.2`)
  - `port2` (LAN): Gateway `10.10.10.1/24` | `Alpine-LAN`: `10.10.10.10/24`
  - `port3` (DMZ): Gateway `10.10.20.1/24` | `Alpine-DMZ`: `10.10.20.10/24`

> **Σημείωση:** Οι ρυθμίσεις που εφαρμόζονται στα Alpine VMs μέσω εντολών `ip` διατηρούνται στη μνήμη (RAM) εκτός αν αποθηκευτούν σε snapshot του VMware Workstation Pro.

## Πολιτικές Firewall & Ροή Κίνησης

- **Implicit Deny:** Η κίνηση ανάμεσα σε διαφορετικές ζώνες απορρίπτεται από προεπιλογή αν δεν υπάρχει ρητός κανόνας `ACCEPT`.
- **`LAN_to_WAN`:** `port2` -> `port1`, NAT ενεργό (Source NAT στη διεύθυνση του `port1`) για έξοδο του LAN στο Internet.
- **`DMZ_to_WAN`:** `port3` -> `port1`, NAT ενεργό (Source NAT στη διεύθυνση του `port1`) για έξοδο της DMZ στο Internet.
- **`LAN_to_DMZ`:** `port2` -> `port3`, `ACCEPT`, περιορισμένο σε `PING` (least privilege) με καταγραφή `All sessions`.
- **Απομόνωση `DMZ -> LAN`:** Δεν επιτρέπεται (`100% packet loss` σε δοκιμές ping από `10.10.20.10` προς `10.10.10.10`).

![Firewall Policies](01-policies.png)
<img width="2560" height="1281" alt="01-policies" src="https://github.com/user-attachments/assets/fa94085f-5f3c-4ba9-ba65-0255309083dd" />


## Logging & Έλεγχος Sessions στο CLI

- **Logging:** Ενεργοποίηση `Log allowed traffic: All sessions` στις σχετικές πολιτικές και έλεγχος μέσω **Log & Report -> Forward Traffic** με πηγή **Memory** (καθώς το lab VM δεν χρησιμοποιεί disk logging).
- **Εντολές ελέγχου στο FortiGate CLI:**
  - `get system session list` (γενική επισκόπηση ενεργών sessions)
  - `diagnose sys session filter dst 8.8.8.8` (φιλτράρισμα συγκεκριμένου προορισμού)
  - `diagnose sys session list` (επιβεβαίωση `proto=1`, `policy_id`, `act=snat` και `act=dnat` για ζωντανό session)
  - `diagnose sys session filter clear` (καθαρισμός ενεργού φίλτρου session)

<img width="828" height="664" alt="02-session-snat" src="https://github.com/user-attachments/assets/52aaf3da-043c-4a45-86d4-40b48cbdafcd" />


![Forward Traffic Logs in Memory](03-logs-memory.png)
<img width="2560" height="1281" alt="03-logs-memory" src="https://github.com/user-attachments/assets/c492bb63-1e2f-4713-83f9-5ec5ca941c81" />


## Troubleshooting & Μαθήματα που Κέρδισα

1. **`No results` στα Forward Traffic logs:** Η πηγή καταγραφής ήταν ρυθμισμένη σε `Disk` ενώ το περιβάλλον υποστήριζε `Memory`· η αλλαγή της πηγής σε `Memory` εμφάνισε κανονικά τα logs.
2. **`Unknown action 0` στο FortiGate CLI:** Επικόλληση μη-ASCII χαρακτήρων στην κονσόλα CLI· λύθηκε με `Ctrl + C` και χρήση καθαρών λατινικών χαρακτήρων (ASCII).
3. **`command parse error before 'filter'` στο `get system session filter`:** Τα φίλτρα sessions στο FortiOS ανήκουν στο `diagnose sys session filter ...` και όχι στο `get system session`.
