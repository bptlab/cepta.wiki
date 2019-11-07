# Research how flink saves data
- internal State
	- (alles?) wird als key/value Pärchen indexiert.
	- wird zB verwendet wenn Windows verschiedene Werte oder aggregate bilden, oder fancy schmancy Transformationen ausgeführt werden.
	- falls checkpointing betrieben wird, wird der state persistiert.
	- kann auf verschieden backends laufen:
	
	1. _MemoryStateBackend_

		alles liegt im Java heap, 
		by default auf 5MB limitiert, kann maximal so groß sein wie der
		JobManager speicher hat.
		=> wahrscheinlich ziemlich ungeeignet.

	2. _FsStateBackend_

		das meiste liegt im FileSystem, Flink behält metadaten bereit.
		hat dementsprechend viel mehr Speicher
		=> wirkt etwas kompliziert, aber wäre evtl. möglich?

	3. _RocksDBStateBackend_

		kann sehr viel state umfassen (== Menge des gesamten Speichers),
		könnte aber uU auch langsamer werden dadurch. 
		Auch mehr Berechnung für Kommunikation Flink <-> Backend, weil
		object de-/serialation.
		=> maybe

# Decide if this method is useful for us

State scheint mehr für internen Flink bums (Variablen, offene Fenster, aggregate) gedacht zu sein, nicht für Datenbanken,
wenn wir diesen Approach wählen, müssten wir wahrscheinlich den größten Datebankkrams selber schreiben (import der ganzen Daten, SQL Anfragen).

_Also eher nein_ 

# Alternative

DatasetAPI; ist eher für die Transformationen der Daten geeignet, nicht dafür sie ständig abrufen zu können.
TableAPI funktioniert scheinbar nur auf Streams

Am einfachsten erscheint es mir erstmal eine klassische relationale Datenbank zu nehmen und auf diese dann via _Asynchronous I/O for External Data Access_ zuzugreifen.

In einer parallelen Funktion können durch asynchrone Datenbankzugriffe
mehrere Anfragen und Antworten gleichzeitig getätigt werden -> mehr Durchsatz, weil weniger insgesamt gewartet werden muss auf Antworten.

Eine geeignete Datenbank müsste demnach asynchrone Datenzugriffe unterstüzten. 

## Flink's Async I/O API

siehe https://ci.apache.org/projects/flink/flink-docs-stable/dev/stream/operators/asyncio.html#async-io-api

__tl;dr:__
Flink unterstützt by itself asynchrone Datenzugriffe. Man müsste nur ein paar funktionen schreiben welche dann dementsprechend mit dem Client interagieren, und dann das Ergebniss so durchreichen.

Timeouts werden wohl unterstützt;
Reihenfolger der Antworten kann wohl auch benutzt werden;
Auch relativ Fault-tolerant


## Welche Datenbanken?

### RocksDB

-wird von Flink als ein StateBackend benutzt.
-Kann primär nur key-value Data speichern, ist als demnach evtl.
nicht für die relationalen Daten die wir haben geeignet.
- kein SQL
- Java Support

Sollte sehr performant sein, wäre also eine Option, wenn wir unsere Daten
demensprechend aufbereiten?

### Postgres

- Java Support als JDBC
- OpenSource? 
- 

- Wir könnten aus Flink wohl auch in postgres reinschreiben:
https://tech.signavio.com/2017/postgres-flink-sink 

_welche anderen Datenbanken könnte man noch nutzen?_ 
