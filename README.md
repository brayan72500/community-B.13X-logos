# community-B.13X-logos
Je veux créer un site
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Recrutement Staff</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h2>Formulaire de Recrutement Staff</h2>
    <form action="ton_script_backend.php" method="POST">
        <label for="pseudo">Pseudo Discord</label>
        <input type="text" id="pseudo" name="pseudo" placeholder="Ex: Alex#1234" required>

        <label for="id_discord">ID Discord</label>
        <input type="text" id="id_discord" name="id_discord" placeholder="Ex: 123456789012345678" required>

        <label for="age">Âge</label>
        <input type="number" id="age" name="age" placeholder="Ton âge" required>

        <label for="experience">Expérience Staff</label>
        <textarea id="experience" name="experience" placeholder="Décris ton expérience staff..." required></textarea>

        <label for="motivation">Motivation</label>
        <textarea id="motivation" name="motivation" placeholder="Pourquoi veux-tu rejoindre le staff ?" required></textarea>

        <label for="disponibilites">Disponibilités</label>
        <input type="text" id="disponibilites" name="disponibilites" placeholder="Ex: Lundi au vendredi 18h-22h" required>

        <button type="submit">Envoyer ma candidature</button>
    </form>
</body>
</html>
