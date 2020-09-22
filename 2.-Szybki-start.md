Klienta GUS inicjujemy w bardzo prosty sposób
```C#
using GUS_lib;
...
//Klient środowiska produkcyjnego
GUS gusClient = new GUS("twój klucz api");
//Klient środowiska SANDBOX
GUS gusClientSanbox = new GUS("twój klucz api",true);
```
Warto pamiętać, że w środowisku sandbox możemy skorzystać z klucza testowego:
`abcde12345abcde12345`