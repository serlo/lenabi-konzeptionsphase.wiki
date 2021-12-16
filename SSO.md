Im Folgenden beschreiben wir, wie unser Prototyp zum Single Sign-On getestet werden kann.

**Wichtig**. Aus einem noch nicht geklärten Grund verschwindet die Login-Erfolgsnachricht nach kurzer Zeit, wenn Sie Firefox oder Brave als Browser benutzen. Auch aus diesem Grund testen wir gerade eine Alternativimplementierung mit einer anderen Bibliothek, bei der dieser Bug nicht auftritt.

<ol>
  <li>
    Öffnen Sie [lenabi.serlo.org/sso](https://lenabi.serlo.org/sso) in Ihrem
    Browser und klicken Sie auf "Jetzt anmelden".
    <p align="center">
      <img width="25%" alt="SSO Seite" src="./images/sso/step1.jpg" />
    </p>
  </li>
  <li></li>
  <li>
    Sie werden auf die Loginseite des DAAD-Portals weitergeleitet. Hier können
    Sie sich mit Ihrem bestehenden DAAD-Nutzerkonto anmelden oder ein neues
    erstellen.
    <p align="center">
      <img width="25%" alt="SSO Seite" src="./images/sso/step2.jpg" />
    </p>
  </li>
  <li>
    Anschließend werden Sie wieder auf [lenabi.serlo.org/sso] weitergeleitet.
    Sie sehen nun, dass Sie eingeloggt sind.
    <p align="center">
      <img width="25%" alt="SSO Seite" src="./images/sso/step3.jpg" />
    </p>
  </li>
  <li>
    Wenn Sie in einem anderen Browsertab auf [das
    DAAD-Portal](https://www-myguide-de-dc.daad.com/) navigieren und auf
    "Anmelden oder registrieren" klicken, müssen Sie kein Formular ausfüllen und
    sind direkt eingeloggt.
  </li>
  <li>
    Wenn Sie sich im [DAAD-Portal](https://www-myguide-de-dc.daad.com/)
    ausloggen und wieder auf
    [lenabi.serlo.org/sso](https://lenabi.serlo.org/sso) navigieren, sehen Sie,
    dass Sie auch in Serlo ausgeloggt wurden.
  </li>
</ol>
