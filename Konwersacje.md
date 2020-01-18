# Konwersacje
Funkcjonalność wprowadzona przez pierwszą grupę projektową. Wiadomości między użytkownikami są przesyłane w formie XML'owych komunikatów.
## Wysyłanie wiadomości
Kiedy użytkownik inicjuje wysyłanie wiadomości rozpoczyna się sprawdzanie czy kanał, którym odbędzie się przesyłanie jest wolny i czy użytkownik nie próbuje wysłać pustej wiadomości. Następnie za pomocą metody SMSSend klasy TrafficController wiadomość jest wysyłana.
```C#
if (trafficController.GetState() == State.OpenedGate && !TextBoxMessage.Text.Equals(""))
{
  messageSendTime = DateTime.Now;
  /// Wysyłanie konkretnej wiadomości do kontaktu, z którym mamy otwartego gate'a
  trafficController.SMSSend(nr.ToString(), null, TextBoxMessage.Text, "", "" + messageSendTime);
  messageSend = true;
}
```
Metoda SMSSend korzysta z metody SendingPacket klasy Connection z argumentem tworzonym przez Medodę SMSSend_REQ klasy xmlCreator(która buduje wiadomość w formie xml'owej) do przesłania wiadomości do centralki.
Następnie wywołuje zdarzenie OnSuccessMessageSend i zapisuje wiadomość do zmiennej typu List<Message> allMessages(zawiera wszystkie wiadomości napisane i otrzymane w danej sesji)
```C#
 public async Task SMSSend(string number, string smsId, string text, string dontBuffer, string userData)
        {
            //lock (connection)
            //{
            await connection.SendingPacket(xmlCreator.SMSSend_REQ(number, smsId, text, dontBuffer, userData, out string rid));
            OnSuccessMessageSend.Invoke(this, xmlInterpreter.SMSError(GetResponse(rid)));

            Message message = new Message();
            message.Text = text;
            message.Number = Int32.Parse(number);
            message.DateTime = DateTime.Now;
            message.IsMine = true;
            message.Buffer = dontBuffer;
            allMessages.Add(message); //Zapisywanie wysłanej wiadomosci
            //}
        }
```

## Odbieranie wiadomości
W zainicjowanej w klasie TrafficController funkcji Start() znajduje się pętla, która wywołuje funkcję GetMessage() co 500ms sprawdzając czy nie przyszły nowe wiadomości. Jeżeli funkcja wykryje nową wiadomość wywołuje zdarzenie OnMessageReviced i dodaje wiadomość do zmiennej allMessages. Na końcu wywołuje funkcję Toast odpowiedzialną za powiadomienia
