# Udostępnianie ekranu
Do zaimplementowania tej funkcjonalności skorzystano z biblioteki rdpencomapi firmy Microsoft.
_[Dokumentacja biblioteki](https://docs.microsoft.com/en-us/windows/win32/api/rdpencomapi/)_

## Działanie
* ### Udostępnianie pulpitu
   Wciśnięcie buttona odpowiedzialnego za udostępnienie pulpitu inicjuje sprawdzenie czy sesja udostępniania ekranu jest aktywna.   
   Jeżeli tak zostaje ona przerwana.   
   ```C#
      x.Close();
      x = null;
      TextBoxMessage.Text = "Udostępnianie przerwane";
   ```   
   
   W przeciwnym zostaje wywołana klasa RDPSession() odpowiedzialna za stworzenie nowej sesji
   ```C#
      x = new RDPSession();
   ```
   Do zdarzenia OnAttendeeConnected(zdarzenie wywoływane po dołączeniu do naszej sesji przez innego użytkownika) dodawana jest funkcja Incoming, która pobiera od uczestnika dane dotyczące poziomu kontroli, który ten chce uzyskać.
   ```C#
       private void Incoming(object Guest)
        {
            IRDPSRAPIAttendee MyGuest = (IRDPSRAPIAttendee)Guest; 
            MyGuest.ControlLevel = CTRL_LEVEL.CTRL_LEVEL_INTERACTIVE;
        }
   ```
   Następnie generujemy zaproszenie i przesyłamy je wraz z szyfrem identyfikującym zaproszenie do innego uczestnika konwersacji za pomocą klasy TrafficControler.
   ```C#
    IRDPSRAPIInvitation Invitation = x.Invitations.CreateInvitation("Trial", "MyGroup", "", 10);
                //ButtonHost.Visibility = Visibility.Hidden; 
                //ButtonStopHost.Visibility = Visibility.Visible; 
                if (trafficController.GetState() == State.OpenedGate)
                {
                    messageSendTime = DateTime.Now;
                    /// Wysyłanie konkretnej wiadomości do kontaktu, z którym mamy otwartego gate'a 
                    TextBoxMessage.Text = "Ekran udostępniony";
                    trafficController.SMSSend(nr.ToString(), null, szyfr2 + Invitation.ConnectionString, "", "" + messageSendTime);
                    messageSend = true;
                }
   ```
* ### Dołączanie do sesji
   Klient otrzymuje zaproszenie z odpowiednim szyfrem je identyfikującym. Po wykryciu tego zdarzenia szyfr jest wykrywany i usuwany z wiadomości a następnie wiadomość ta jest przesyłana do funkcji TypeText z argumentem, który nadal identyfikuje ją jako zaproszenie.

   ```C#
   bool zawiera2 = false;
   if (msgNow.Text.Contains(szyfr2)) { zawiera2 = true; } 
   if (zawiera2 == true)
      {
       msgNow.Text = msgNow.Text.Replace(szyfr2, "");
       TypeText(trafficController.FindName(msgNow.Number.ToString()), msgNow.Text, msgNow.DateTime, false, true);
      }
   ```
   Funkcja TypeText wykrywa informacje o nadawcy i godzinie nadania wiadomości oraz jej typ po czym przesyła te dane wraz z wiadomością do odpowiedniej funkcji. W przypadku otrzymania wiadomości i zidentyfikowaniu jej jako zaproszenie wywołuje funkcję SetHyperlink2
  ```C#
  if (inv == true) { SetHyperlink2((who + ": " + datatime + "\n" + "?" + message + "\n")); }
   ```
   Funkcja SetHyperlink2 odpowiedzialna jest za końcowy wygląd zaproszenia po stronie klienta oraz ustawia zdarzenie Click dla tego zaproszenia. Zdarzenie to wywoła funkcję OpenViewer, która jako argument przyjmuje nasze zaproszenie.
   Wywołanie funkcji OpenViewer rozpocznie próbę nawiązania połączenia z sesją określoną w zaproszeniu. Próba ta inicjalizuje klasę ScreenViewer i wykorzystuje jej metodę Connection do nawiązania połączenia. Następnie uruchamia okno tej klasy.
  ```C#
   string inv = Invitation;
   xy = new ScreenViewer(this);
   xy.Connection(inv); 
   xy.Show();
   ```
   Po uruchomieniu okna użytkownik ma pełną kontrolę nad komputerem udostępniającego.
   Zamknięcie okna spowoduje zdarzenie, które wywoła funkcję StopViewing klasy ChatPage , która zakończy połączenie między użytkownikami.
  ```C#
    xy.Disconnection();
    xy.Close();
   ```