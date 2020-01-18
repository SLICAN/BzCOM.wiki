# Udostępnianie ekranu
Do zaimplementowania tej funkcjonalności skorzystano z biblioteki rdpencomapi firmy Microsoft.
_[Dokumentacja biblioteki](https://docs.microsoft.com/en-us/windows/win32/api/rdpencomapi/)_

## Działanie
* ### Udostępnianie pulpitu
   Wciśnięcie buttona odpowiedzialnego za udostępnienie pulpitu inicjuje sprawdzenie czy sesja udostępniania ekranu jest aktywna.   
   Jeżeli tak zostaje ona przerwana.   
   `x.Close();   x = null;   TextBoxMessage.Text = "Udostępnianie przerwane";`   
   
   W przeciwnym zostaje wywołana klasa RDPSession() odpowiedzialna za stworzenie nowej sesji i generowanie zaproszeń klasy IRDPSRAPIInvitation dzięki którym klient jest wstanie się z nią połączyć.
      Następnie wygenerowane wcześniej zaproszenie