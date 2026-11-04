## Skämt & Sido AB Transport
## System av behörigheter
På vår linuxserver har vi satt upp grupper (IT, Ekonomi, Lager, Ledning) och skapat mappar enligt för avdelningarna (IT, Ekonomi, Lager, Ledning, Gemensam) där rättigheterna är satt enligt följande kommandon
(Group mappen)
sudo chown root:gruppnamn /srv/samba/share/sst/gruppnamn
(SetGID) 
sudo Chmod 2770 /srv/samba/share/sst/gruppnamn
på gemensamma mappen (Sticky bit) 
sudo Chmod 1777 /srv/samba/share/sst/gemensam