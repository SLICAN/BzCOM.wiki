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
```C#
public void GetMessage()
        {
            Message message = xmlInterpreter.GetSMSReceive_EV();
            if (message.Text == null)
                return;
            OnMessageReceived?.Invoke(this, message);
            allMessages.Add(message);
            Toast(message);//Zapisywanie otrzymanej wiadomosci
        }
```
Zdarzenie sprawdza czy nasza wiadomość zawiera szyfry identyfikujące typ wiadomości, jeżeli nie ma uznaje ją za zwykłą wiadomość i wywołuje Funkcję TypeText bez argumentów wskazujących na transer plików lub udostępnianie pulpitu
```C#
TypeText(trafficController.FindName(msgNow.Number.ToString()), msgNow.Text, msgNow.DateTime);
```
Funkcja ta po otrzymaniu zwykłej wiadomości wywołuje funkcję SetTextHTML do której jako argumenty dołącza informacje o czasie nadania, wiadomości i nadawcy.
```C#
SetTextHTML(who + ": " + datatime + "\n" + "" + message + "\n");
```
Funkcja SetTextHTML odpowiada za wygląd otrzymanej wiadomości oraz wyświetlenie jej w odpowiednim polu tekstowym
```C#
private void SetTextHTML(string text)
        {
            if (Chat.Dispatcher.Thread == Thread.CurrentThread)
            {

                //   Chat.Text += text;
                // Chat.Text = Chat.Text + text;
                Border borderOkienka = new Border();
                if (text.Substring(0, 2) == "Ja")
                {
                    borderOkienka.Background = new SolidColorBrush(Color.FromRgb(3, 145, 253));
                    borderOkienka.HorizontalAlignment = HorizontalAlignment.Right;
                }
                else {
                    borderOkienka.Background = new SolidColorBrush(Color.FromRgb(68, 68, 68));
                    borderOkienka.HorizontalAlignment = HorizontalAlignment.Left;

                }

                borderOkienka.CornerRadius = new CornerRadius(4);
                borderOkienka.BorderThickness = new Thickness(1);

                //b.BorderThickness = new Thickness{Top=1, Bottom=0, Left=1, Right=1}; 

                TextBlock textBlock = new TextBlock();
                textBlock.TextWrapping = TextWrapping.Wrap;
                textBlock.Text += text;
                textBlock.Foreground = new SolidColorBrush(Colors.White);
                borderOkienka.Child = textBlock;
                stackPanelBorder.Children.Add(borderOkienka);
            }
            else
            {
                Console.WriteLine("SetTextHTML");
                SetTextCallBack f = new SetTextCallBack(SetTextHTML);
                Dispatcher.Invoke(f, new object[] { text });
            }
            if (ScrollViewerChat.VerticalOffset == ScrollViewerChat.ScrollableHeight)
            {
                ScrollViewerChat.ScrollToEnd();
            }
        }
```