# En bref

Toutes les opérations système doivent avoir une route d'API et un test approprié. Certaines ont, en plus, une vue lorsqu'il est nécessaire d'afficher l'information.

# Mise en situation

Vous avez besoin d'afficher des informations à l'utilisateur (ex.: tous les cours d'un enseignant). Vous créez une route qui appelle l'opération système appropriée et qui retourne une vue. Un test vérifie que la route fonctionne (code `HTTP` 200) et qu'elle retourne du contenu en `HTML`.

Le code du routeur qui retourne la vue :

```ts
/**
 * Affiche tous les cours d'un enseignant
 */
public obtenirCours(req: Request, res: Response, next: NextFunction)
{
    const enseignantId = req.params.enseignantId;
    
    try
    {
        const cours = this.controleurCours.obtenirCours(enseignantId);
        res.render("listeCours", {"cours": cours});
    }
    catch (error)
    {
        console.log(error.message);
        handleError(error, res);
    }
}
```

Le test de la route qui retourne la vue :

```ts
// enseignant est une variable qui contient l'identifiant de l'enseignant
describe("Cours", () =>
{
    test("Tous les cours d'un enseignant s'affichent", async () =>
    {
        const response = await request.get("/cours/" + enseignant);
        
        expect(response.status).toBe(200);
        expect(response.type).toBe("text/html");
    });
});
```

# Le problème

Le test ne permet pas de vérifier que les bonnes informations sont retournées. Dans votre code, il y a peut-être une erreur qui affiche les cours d'un autre enseignant ou même de tous les enseignants. Vérifier la présence des informations dans le contenu `HTML` n'est pas une bonne solution. Un test d'interface utilisateur est long à réaliser et devra être modifié dès que l'interface sera mise à jour (cela peut arriver régulièrement).

Aussi, il n'est pas possible de fournir, optionnellement, un API public à des tiers puisque les informations brutes (en `JSON`) ne sont pas disponibles. Les extraire du contenu `HTML` n'est pas une bonne solution, comme expliqué précédemment.

# La solution

Une route d'API qui retourne les informations brutes ainsi que les tests appropriées (qui valident les informations retournées) doivent être ajoutés en plus de la vue. Cela permet de valider que l'opération système `obtenirCours` retourne les bonnes informations et d'ouvrir l'API à des tiers.

Le code de la route d'API :

```ts
/**
 * Retourne tous les cours d'un enseignant
 */
public obtenirCours(req: Request, res: Response, next: NextFunction)
{
    const enseignantId = req.params.enseignantId;
    
    try
    {
        const cours = this.controleurCours.obtenirCours(enseignantId);
        res.response({"cours": cours});
    }
    catch (error)
    {
        console.log(error.message);
        handleError(error, res);
    }
}
```

Le test de la route d'API :

```ts
// cours1, cours2 et cours3 sont des objets JavaScript qui contiennent les informations de trois cours
describe("Cours", () =>
{
    test("Tous les cours d'un enseignant sont retournés", async () =>
    {
        const response = await request.get("api/v1/cours/" + enseignant);
        
        expect(response.status).toBe(200);
        expect(response.type).toBe("application/json");
        expect(response.body.cours).toMatchObject([
            cours1,
            cours2,
            cours3
        ]);
    });
});
```

Pour plus d'informations, voir [la documentation d'ExpressJS](https://expressjs.com/en/guide/routing.html)