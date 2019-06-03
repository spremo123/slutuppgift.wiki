Installera AD

* När du har gått in på serverhanteraren klicka på lägg till roller och funktioner knappen.
* Sedan trycker du nästa.
* Lämna "Rollbaserad eller funktionsbaserad installation" tryck nästa.
* Hitta servern i listan markera den och tryck på nästa.
* Välj serverrollen "Active Directory Domain Services" Lägg till roller och funktioner, tryck på lägg till funktioner. klicka sedan nästa
* I funktioner behövs inget ändras. Tryck enbart på nästa.
* I AD DS tryck på nästa.
* Bekräfta installationen genom att trycka på installera. När installationen är klar tryck på stäng.

**Nu är AD installationen klar**

* En gul triangel borde synas bredvid en flagga i den övre delen av serverhanteraren. Tryck på flaggan.
* Där det står att konfiguration behövs till AD DS Tryck på "Befordra den här servern till en domänkontrollant".
* Välj lägg till ny skog och skriv i fältet vad ditt rotdomännamn ska vara. Klicka på nästa.
* Välj rätt funktionsnivåer. Välj lösenord. Tryck på nästa. Tryck på nästa i "DNS-alternativ".
* Välj NetBIOS-domännamn. tryck nästa.
* I "sökvägar" behövs inget göras, tryck nästa.
* I "Granskningsalternativ" kan man läsa om det man gjort om något behövs ändras gör det, om allt är rätt tryck på nästa.
Om allt har gått som det ska trycka på installera.

**Nu är AD:et konfigurerat klart**

OU

* I serverhanteraren tryck på AD DS på den vänstra sidan. Högerklicka på den server som du vill skapa Ditt OU i. Tryck sen på Active Directory sedan användare och datorer.
*Tryck på din skog som visas på vänstra sidan. Högerklicka sen i den tomma ytan, dra sen musen till nytt och sen tryck på organisationsenhet.
* Välj ett namn till ditt OU till exempel Umeå. Klicka sen på OK.
* När du är i OU, Högerklicka i det tomma området och gör samma sak men tryck nu på Grupp.
* Välj nu ett gruppnamn i mitt projekt valde jag (Users) tryck sen OK. Jag har även gjort en grupp som heter (Computers) och en som heter (Servers), alla i samma OU.
* Skapa en organisationsenhet så man kan organisera användare och datorer på ett och samma ställe.

* I organisationsenheten skapa en användare. högerklicka i organisationsenheten och i "nytt" tryck på Användare.
* En användare behöver ett namn, ett användarnamn och ett lösenord.
* Jag skapade också tre andra grupper (Revisor, Admin och Ledning), det gjorde jag på samma sätt som dem andra grupperna.
* För att sätta en användare i en grupp dubbelklicka på en användare och medlem i. Tryck på Lägg till sen skriv in gruppen som användaren ska vara i textfältet. 

**Nu är OU klart**










