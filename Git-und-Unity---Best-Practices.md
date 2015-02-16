Vor jedem Commit mit neuen Dateien unbedingt "File/Save Project" ausführen. Unity legt neben jedem Asset eine meta-Datei an, die eine zufällig generierte ID enthält.
Wenn diese beim Commit noch nicht da war, gibt's unnötige Konflikte.

Library und Temp sind in der gitignore, genau wie irgendwelche sln-Dateien oder sonstiger Kram externer IDEs. Sollte irgendetwas außer Assets/ und ProjectSettings/ in der Stage landen, gerne mit in die gitignore damit.

Szenen und Prefabs lassen sich mit meinem Tool (GitMerge) mergen. Das Ding ist aber noch beta. Wenn es euch etwas zerschießen sollte, git reset --hard.