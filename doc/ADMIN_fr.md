Remark42 doit être installé à la **racine d'un domaine** (par exemple `comments.example.com`) : son widget et son interface d'administration utilisent des URL absolues `/api/v1/...` codées en dur.

Les méthodes de connexion se gèrent depuis le panneau de configuration de l'application (commentaires anonymes, identifiants OAuth GitHub/Google). Après une modification, le service est redémarré automatiquement.

Le compte administrateur se connecte via le **lien magique par e-mail** : un mail de confirmation est envoyé à l'adresse de l'administrateur YunoHost, et les droits d'administration sont déjà accordés (`ADMIN_SHARED_ID` est pré-calculé à partir du hash de l'adresse). Le courrier sortant utilise le postfix local de YunoHost sur le port 25 — vérifiez que le mail du domaine fonctionne, sinon personne ne pourra se connecter sauf via les fournisseurs OAuth configurés.

Exemple d'intégration pour votre site (remplacez l'URL) :

```html
<div id="remark42"></div>
<script>
  var remark_config = {
    url: location.href, site: "remark",
    server_url: "https://remark42.example.com",
    components: ["embed"],
  };
  (function (c, s) {
    for (var i = 0; i < c.length; i++) {
      var d = document, n = d.createElement("script"),
        f = d.getElementsByTagName("script")[0];
      n.async = !0; n.src = c[i].server_url + "/web/" + c[i].components[i] + ".js";
      f.parentNode.insertBefore(n, f);
    }
  })([remark_config]);
</script>
```

La configuration se trouve dans `/etc/remark42/env` (gérée — régénérez-la via le panneau de configuration plutôt qu'en l'éditant à la main). Données : `/home/yunohost.app/remark42`. Journaux : `/var/log/remark42/`.
