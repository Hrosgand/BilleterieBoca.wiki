# Wiki 

## Introduction 

Cette application permet de calculer le prix des billets en fonction de la tribune et du match sélectionné. De plus, elle permet de voir l'équipe titulaire.

## Partie Fonctionnel 

### Ecran de Connexion :

![](https://42.meup.org/gOIQnwbk/Capture%20d%C3%94%C3%87%C3%96e%E2%95%A0%C3%BCcran%202018-04-19%20a%E2%95%A0%C3%87%2016.30.45.png)

Si les identifiants sont incorrects, un message d’erreur s’affiche.

![](https://42.meup.org/pXXP3wQh/Capture%20d%C3%94%C3%87%C3%96e%E2%95%A0%C3%BCcran%202018-04-19%20a%E2%95%A0%C3%87%2016.31.27.png)

### Accueil : 
L’accueil est séparé en deux onglets :

Le premier permet, en fonction du match sélectionné et de la tribune choisie, de calculer le prix de la place et de situer sur le plan, à droite de l'écran, la position de la tribune.

Exemple 1:
![](https://42.meup.org/voZM0lk5/Capture%20d%C3%94%C3%87%C3%96e%E2%95%A0%C3%BCcran%202018-04-19%20a%E2%95%A0%C3%87%2016.32.46.png)

Exemple 2:
![](https://42.meup.org/RUmsSpat/Capture%20d%C3%94%C3%87%C3%96e%E2%95%A0%C3%BCcran%202018-04-19%20a%E2%95%A0%C3%87%2016.32.19.png)

Le second onglet affiche les joueurs et leurs dispositions sur le terrain. De plus il y a la possibilité de les déplacer sur le terrain affiché.
![](https://42.meup.org/RW7nuZOz/Capture%20d%C3%94%C3%87%C3%96e%E2%95%A0%C3%BCcran%202018-04-19%20a%E2%95%A0%C3%87%2016.35.23.png)

## Partie Technique

### Base de Donnée
Voici le schéma de la base de donnée utilisé:

![BDD](https://42.meup.org/87iYvOlm/bdd.PNG)

### Les Méthodes Importantes 

private void btnConnection_Click(object sender, EventArgs e)
        {
            if (bSvc.getSociosByNumeroEtMdp(txbLogin.Text, txbMdp.Text))
            {
                Acceuil a = new Acceuil();
                a.Show();
            }
            else
            {
                MessageBox.Show("Indentifiants incorrects");
            }
        }

public Boolean getSociosByNumeroEtMdp(String numSocio, String mdp)
        {
            List<Socios> lS = getListSocios();
            foreach (Socios s in lS)
            {
                if (numSocio == s.numSocio && mdp == s.mdp)
                {
                    return true;
                }
            }
            return false;           
        }

Cette méthode permet de vérifier les identifiants et la possibilité de se connecter


foreach (Match m in bS.getListMatchs())
            {
                cbxMatch.Items.Add(m.intitule);
            }

foreach (Tribunes t in bS.getListTribunes())
            {
                cbxTribunes.Items.Add(t.nom);
            }

Ces deux boucles servent à alimenter les deux combo-box (Match et Tribunes) pour l'écran Accueil.





