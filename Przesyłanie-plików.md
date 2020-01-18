# Przesyłanie plików
Do zaimplementowania tej funkcjonalności skorzystano z GoogleDriveApi. [Dokumentacja Api](https://googleapis.dev/dotnet/Google.Apis.Drive.v3/latest/api/Google.Apis.Drive.v3.html)
## Udostępnianie plików w konwersacji
### Wysyłanie
Kiedy użytkownik wysyłający wciśnie button inicjujący wysyłanie pliku spowoduje załadowanie danych potrzebnych do wymiany, a następnie wywołuje funkcję CheckFolderDriveExist, która sprawdza czy foldery użytkowników biorących udział w wymianie istnieją i tworzy je w przeciwnym wypadku.
```C#
    UserCredential credential;
    using (var stream = new FileStream("credential.json", FileMode.Open, FileAccess.Read))
    {
       string credPath = "token.json";
       credential = GoogleWebAuthorizationBroker.AuthorizeAsync(
       GoogleClientSecrets.Load(stream).Secrets,
       Scopes,
       "user",
       CancellationToken.None,
       new FileDataStore(credPath, true)).Result;
       Console.WriteLine("Credential file saved to: " + credPath);
    }
    var service = new DriveService(new BaseClientService.Initializer()
    {
       HttpClientInitializer = credential,
       ApplicationName = ApplicationName,
    });
    CheckFolderDriveExist(service, mynumber.ToString());
```    
Następnie wyświetli się okno dialogowego w którym wysyłający może wybrać plik do przesłania po czym wywołuje funkcję UploadToDrive, która wysyła plik do folderu użytkownika wysyłającego na Dysku Google. Następnie wiadomość z kluczem identyfikującym przesyłanie pliku i ścieżką dostępu do niego jest przesyłana do odbiorcy.

```C#
 string spath = "";
 string typ = "";
 string filename = "";
 string folder_id = "";
 OpenFileDialog fileDialog = new OpenFileDialog();
 Nullable<bool> dialogOK = fileDialog.ShowDialog();
 if (dialogOK == true)
 {
    spath = fileDialog.FileName;
    typ = System.IO.Path.GetExtension(spath);
    filename = System.IO.Path.GetFileName(spath);
 }
 folder_id = CheckFolderDriveExist(service, mynumber.ToString() + "_" + nr.ToString());
 UploadToDrive(service, filename, spath, typ, folder_id);
 Console.WriteLine("Nazwa " + folder_id);
 Console.WriteLine("Typ " + typ);

 if (trafficController.GetState() == State.OpenedGate)
 {
    messageSendTime = DateTime.Now;          
    TextBoxMessage.Text = "Plik wysłany";
    trafficController.SMSSend(nr.ToString(), null, szyfr + filename, "", "" + messageSendTime);
    messageSend = true;
 }
```
Po tym wszystkim wywoływana jest funkcja DeleteAfter30, która wyszukuje pliki starsze niż 30 dni i usuwa je z dysku.

### Pobieranie plików z dysku
Klient otrzymuje wiadomość z kluczem identyfikującym ją jako transfer plików i ścieżką dostępu do tego pliku.
Po wykryciu tego zdarzenia szyfr jest wykrywany i usuwany z wiadomości a następnie wiadomość ta jest przesyłana do funkcji TypeText z argumentem, który nadal identyfikuje ją jako transfer plików.
```C#
bool zawiera = false;
if (msgNow.Text.Contains(szyfr)) { zawiera = true; } 
if (zawiera == true)
   {
    msgNow.Text = msgNow.Text.Replace(szyfr, "");
    TypeText(trafficController.FindName(msgNow.Number.ToString()), msgNow.Text, msgNow.DateTime, true);
   }
```
Funkcja TypeText wykrywa informacje o nadawcy i godzinie nadania wiadomości oraz jej typ po czym przesyła te dane wraz z wiadomością do odpowiedniej funkcji. W przypadku otrzymania wiadomości i zidentyfikowaniu jej jako transfer plików wywołuje funkcję SetHyperlink
```C#
if (hyper == true) { SetHyperlink((who + ": " + datatime + "\n" + "?" + message + "\n")); }
```
Funkcja SetHyperlink odpowiedzialna jest za końcowy wygląd przesyłania pliku po stronie klienta oraz ustawia zdarzenie Click dla stworzonego hiperłącza. Zdarzenie to wywoła funkcję download, która jako argument przyjmuje dostarczoną ścieżkę oraz numer użytkownika obierającego. Wywołanie funkcji download zainicjuje czynności, które wystąpiły przy wysyłaniu pliku(ładowanie danych potrzebnych do odbioru, wywoła funkcję CheckFolderDriveExist, sprawdzającą czy folder użytkownika istnieje itd.) Następnie wyświetlone zostanie okno dialogowe przez które użytkownik będzie musiał wskazać gdzie zapisać odebrany plik. Na koniec wywoływana jest funkcja move, która przenosi plik na dysku z folderu wysyłającego do folderu odbierającego

```C#
public void download(string file, string folderName_)
        {

            UserCredential credential;
            using (var stream = new FileStream("credential.json", FileMode.Open, FileAccess.Read))
            {
                string credPath = "token.json";
                credential = GoogleWebAuthorizationBroker.AuthorizeAsync(
                    GoogleClientSecrets.Load(stream).Secrets,
                    Scopes,
                    "user",
                    CancellationToken.None,
                    new FileDataStore(credPath, true)).Result;
            }
            var service = new DriveService(new BaseClientService.Initializer()
            {
                HttpClientInitializer = credential,
                ApplicationName = ApplicationName,
            });
            string FileId;
            string folderNameID = GetIDFolder(service, mynumber.ToString());
            //MOZE TUTAJ FOLDER PODMIENIC
            CheckFolderDriveExist(service, mynumber.ToString());
            bool movebool = true;
            if (CheckFileinFolderExist(service, file, folderNameID) == true)
             {
                 FileId = GetIDFile(service, file, mynumber.ToString());
                 movebool = false;
             }
            else { FileId = GetIDFile(service, file, folderName_); }
            //FileId = GetIDFile(service, file, folderName_);
            Console.WriteLine("MOVE BOOL " + movebool);

            string spath = "";
            file = file.Remove(file.Length - 1, 1);
            string typ_ = "";
            typ_ = System.IO.Path.GetExtension(file);
            SaveFileDialog fileDialog = new SaveFileDialog();

            fileDialog.Filter = CheckExtensionForSaveDialog(typ_);
            fileDialog.FileName = file;
            fileDialog.AddExtension = true;

            Nullable<bool> dialogOK = fileDialog.ShowDialog();

            if (dialogOK == true)
            {
                spath = fileDialog.FileName;
            }
            GetFileFromDrive(service, FileId, spath);
            Console.WriteLine("ID after download " + folderName_);
            string done = move(service, FileId, folderNameID, folderName_, movebool);
            Console.WriteLine(done);
        }


        public string move(DriveService service, string fileid, string folderid, string folderToDelete, bool move = true)
        {
            if (move == true)
            {
                var request = service.Files.Get(fileid);
                request.Fields = "parents";
                var file = request.Execute();
                string previousParents = String.Join(",", file.Parents);

                var updateRequest = service.Files.Update(new Google.Apis.Drive.v3.Data.File(), fileid);
                updateRequest.Fields = "id,parents";
                updateRequest.AddParents = folderid;
                updateRequest.RemoveParents = previousParents;
                file = updateRequest.Execute();
                folderToDelete = GetIDFolder(service, folderToDelete);
                if (file != null)
                {
                    service.Files.Delete((folderToDelete)).Execute();

                    return "Success";
                }
                else
                {
                    return "Fail";
                }
            }
            else { return "Nie wymagało przesunięcia"; }
        }
```




