# Fragen zum SAP Aufbau
* In `ovv_klvl_title`, `ovv_klvl_comment`, `ovv_klvl_periods`, `ovv_klvl_po` gibt es viele Dopplungen.
  * Gibt es diese Informationen jeweils pro KLVL pro Semester, oder nur pro KLVL? Bei erstem: Fehlt bei den JOINS irgendetwas wie `t1.peryr = t2.peryr AND t1.perid = t2.perid`? Bei zweitem wär das angenehmer, die Semester eines KLVL in einer eigenen Tabelle zu haben, und aus den anderen Tabellen rauszuhalten.
  * Beispiele: `SELECT * FROM ovv_klvl_* WHERE objid = '10009102'`
* Sind KLVL die "Entitäten", die für den Import ins Learnweb interessant sind, und die `E`/`EL`-Veranstaltungen zumindest dafür uninteressant?
* Was sollte als externe ID für Kurse benutzt werden? Spontan wäre mir `short-peryr-perid` (z.B. `V00000425100-2023-001`) in den Sinn gekommen.
  * objid oder short?
  * otype?
  * peryr und perid dazu?
* Kann `ovv_klvl_po` in (z.B.) `ovv_klvl_lehr` und `ovv_klvl_org` aufgetrennt werden? Generell brauchen wir mehr Informationen darüber, wie die Organisationsstruktur in SAP aufgebaut ist, um die Kurse irgendwie in sinnvollen Kategorien erstellen zu können.
* Kann es mehrere title / comment records tablisten pro (objid, peryr, perid) mit unterschiedlichen begda/endda geben? Wenn ja, welche soll außerhalb aller Datumsranges angezeigt werden?
* Andere Sachen, bei denen nur geguckt werden sollte, dass es kein systematisches Problem gibt.
  * `SELECT * FROM ovv_klvl_title WHERE objid = '10026839';`
    Doppelter gleicher record, nur der (unwichtige) stext unterschiedlich.
  * Uninteressant, wenn wir die e_ Tabellen nicht brauchen, aber: 
    `SELECT * FROM ovv_e_klvl WHERE objid_klvl = '10009102';` Gibt eine Veranstaltung Varianten von Hybriden Automaten zurück. Das passt potenziell nicht zu den klvl tabellen, die bei der objid irgendwas Psychologisches enthalten.