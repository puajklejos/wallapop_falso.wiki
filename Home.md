Welcome to the wallapop_falso wiki!

- La funció query($query), prepara una consulta a la base de dades, amb $query ja carregat.
- La funció bind($param, $value, $type = null), amb aquesta funció agafarem les dades necesàries per a duu a terme la consulta a la bases de dades. I segons el tipus de valor que siguin els paràmetres assignarem un tipus de valor (INT, STRING o NULL)
- La funció execute($stmt), executa la funcó del query ja carregada i retorna el resultat.
- La funció resultset(), retorna l'array completa de l'execusió de la funció execute().
- La funció single(), es el mateix que execute per només amb un resultat.
- La funció rowCount(), retorna totes es fileres que retorna la consulta.
- La funció lastInsertId(), retorna el últim ID afegit a la base de dades segons la consulta realitzada.
- Les funcions beginTransaction(), endTransaction() i cancelTransactio(), serveixen per començar, parar i cancelar respectivament una transacció d'una consulta.
- la funció debugDumpParams(), retorna tots els error que hi ha hagut a la consulta realitzada. 