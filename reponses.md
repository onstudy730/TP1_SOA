# TP1 - SOAP et WSDL

Brahim Egdala - 24173

Les réponses sur les échanges HTTP et les fichiers générés sont des résultats attendus, à vérifier en exécutant les projets.

## Étape 1
1. `@WebService` déclare le service et `@WebFault` déclare la faute métier.
2. JAXB utilise le constructeur vide pour créer les objets pendant la désérialisation XML.

## Étape 2
1. URL : `http://localhost:8080/bib/EmpruntService`. Les opérations sont `emprunterLivre` et `rendreLivre`. Les messages attendus sont `emprunterLivre`, `emprunterLivreResponse`, `rendreLivre` et `rendreLivreResponse`.
2. Le binding est document/literal, SOAP 1.1.
3. Les deux champs sont de type `xs:string`. Le motif ISBN est dans le code Java, pas dans le XSD généré.
4. Non, les paramètres locaux ne sont pas qualifiés dans la partie A.
5. HTTP transporte la requête POST et la réponse. XML représente les données. SOAP définit l'enveloppe, le Header, le Body et les Faults. WSDL décrit le contrat du service.

## Étape 3
1. Le binding SOAP sur HTTP utilise POST pour transporter l'enveloppe dans le corps de la requête.
2. Non, le jeton est facultatif car mustUnderstand vaut 0 par défaut.
3. Une faute VersionMismatch est attendue car le binding est SOAP 1.1 et l'enveloppe est SOAP 1.2.
4. Il faut écrire Envelope avec une majuscule, corriger le namespace bib en http://supnum.mr/bib, fermer avec bib:rendreLivre, placer Header avant Body et remplacer bib:numero par numeroEmprunt sans préfixe. Un mauvais nom de paramètre peut être ignoré et donner null par désérialisation, notamment avant la validation de l'étape 4. Le comportement exact du Header mal placé dépend du parseur.

## Étape 4
1. ISBN invalide : Client, « ISBN mal formé : 978-2-10 », HTTP 500 attendu. Livre indisponible : Server, « Livre indisponible », HTTP 500 attendu.
2. detail contient LivreIndisponible avec isbn et retourPrevu. Le wsdl:fault référence le message qui renvoie au type défini dans le XSD.
3. Server est attendu pour l'exception métier déclarée. Ce n'est pas une panne du serveur ; je choisirais Client si le client doit modifier sa demande.
4. Avec 1, un Header non compris provoque MustUnderstand. Avec 0, il peut être ignoré.
5. SOAP 1.2 utilise Code/Value, Reason/Text et Detail, avec Sender ou Receiver. SOAP 1.1 utilise faultcode, faultstring et detail, avec Client ou Server.

## Étape 5
1. Opération : emprunterLivre. Message de faute : LivreIndisponibleFault. SOAPAction : http://supnum.mr/bib/emprunterLivre.
2. Signature attendue : `EmpruntType emprunterLivre(String idAdherent, String isbn) throws LivreIndisponibleFault`.
3. XMLGregorianCalendar au lieu de String, car le contrat utilise xs:date.
4. LivreIndisponibleFault, d'après le nom du message de faute (nom exact à vérifier après wsimport).

## Étape 6
1. Le WSDL fourni est publié avec le motif ISBN et xs:date.
2. Oui, il faut qualifier idAdherent et isbn avec bib car elementFormDefault vaut qualified. Il faut aussi adapter SOAPAction.
3. Sans SchemaValidation, le motif n'est pas automatiquement contrôlé. Avec l'annotation, une faute de validation SOAP est attendue (code et texte exacts à vérifier).
4. Sans wsdlLocation, le WSDL peut être régénéré depuis les annotations. Le motif ISBN peut disparaître et les détails du contrat changer.

## Conclusion
1. La partie A utilise xs:string pour la date et ne contient pas le motif ISBN. La partie B utilise xs:date et IsbnType avec un motif.
2. En code-first, renommer dateRetour peut modifier le contrat et casser les clients existants. En contract-first, le WSDL reste la référence.
3. Contract-first pour Paiement car plusieurs équipes et langages utilisent le service. Code-first pour le prototype de deux jours.
