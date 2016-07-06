## > .htaccess
Die mitgelieferte `.htaccess` verbietet d.Z. nur den Zugang zu Dateien mit `.inc.php` und bietet keinen ausreichenden Schutz, es sollten daher unbedingt weitere Maßnahmen ergriffen werden.

Bsp: `0 710 `Ordner oder `0 640 `Files und `700` für `*.inc.php etc.`

In den Subfolders sollten vll. auf noch `.htaccess` rein 