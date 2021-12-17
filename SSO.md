Im Folgenden beschreiben wir, wie unser Prototyp zum Single Sign-On getestet werden kann.

**Wichtig**. Wenn Sie Firefox oder Brave als Browser benutzen, schalten Sie die [Tracking Protection](https://praxistipps.chip.de/schutz-vor-aktivitaetenverfolgung-deaktivieren-so-gehts_105621) bei unserer Seite aus. So verschwindet die Login-Erfolgsnachricht nach kurzer Zeit nicht. Wir testen gerade eine Alternativimplementierung, bei der dieser Bug nicht auftritt.

<ol>
  <li>
    Öffnen Sie
    <a href="https://lenabi.serlo.org/sso" target="_blank" rel="noopener"
      >lenabi.serlo.org/sso</a
    >
    in Ihrem Browser und klicken Sie auf "Jetzt anmelden".
    <p align="center">
      <img width="80%" alt="SSO Seite" src="./images/sso/step1.jpg" />
    </p>
  </li>
  <li>
    Sie werden auf die Loginseite des DAAD-Portals weitergeleitet. Hier können
    Sie sich mit Ihrem bestehenden DAAD-Nutzerkonto anmelden oder ein neues
    erstellen.
    <p align="center">
      <img width="80%" alt="SSO Seite" src="./images/sso/step2.jpg" />
    </p>
  </li>
  <li>
    Anschließend werden Sie wieder auf
    <a href="https://lenabi.serlo.org/sso" target="_blank" rel="noopener"
      >lenabi.serlo.org/sso</a
    >
    weitergeleitet. Sie sehen nun, dass Sie eingeloggt sind.
    <p align="center">
      <img width="80%" alt="SSO Seite" src="./images/sso/step3.jpg" />
    </p>
  </li>
  <li>
    Wenn Sie in einem anderen Browsertab auf das
    <a href="https://www-myguide-de-dc.daad.com/" target="_blank" rel="noopener"
      >DAAD-Portal</a
    >
    navigieren und auf "Anmelden oder registrieren" klicken, müssen Sie kein
    Formular ausfüllen und sind direkt eingeloggt.
  </li>
  <li>
    Wenn Sie sich im
    <a href="https://www-myguide-de-dc.daad.com/" target="_blank" rel="noopener"
      >DAAD-Portal</a
    >
    ausloggen und wieder auf
    <a href="https://lenabi.serlo.org/sso" target="_blank" rel="noopener"
      >lenabi.serlo.org/sso</a
    >
    navigieren, sehen Sie, dass Sie auch in Serlo ausgeloggt wurden.
  </li>
</ol>
