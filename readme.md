# Générer paire de clé RSA Win vers linux

## 1) Générer la paire de clés avec PuTTYgen (Windows)

Recommandé : Ed25519 (moderne/rapide). Sinon RSA 4096 si compat héritée.

- Lance PuTTYgen.

- Type of key to generate : EdDSA (Ed25519) ou RSA (4096 bits).

- Clique Generate puis bouge la souris.

- (Conseillé) Mets une Key passphrase.

- Copie la clé publique depuis la grande zone : “Public key for pasting into OpenSSH authorized_keys file”
→ Ça doit commencer par ssh-ed25519 ou ssh-rsa et tenir sur une seule ligne.

- Save private key → C:\Users\Utilisateur\\.ssh\cle.ppk (format PuTTY pour connexion via ce dernier).

- Pour se connecter avec un autre client ssh: Conversions → Export OpenSSH key → C:\Users\<toi>\.ssh\cle

- Crée le fichier C:\Users\utilisateur\\.ssh\config et colle:

```
Host nomduserveur
  HostName 192.168.1.50 
  User root
  Port 22
  IdentityFile C:/Users/<toi>/.ssh/cle
  IdentitiesOnly yes
  AddKeysToAgent yes
```

## 2) Ajouter la clé publique sur serveur

Sur le serveur linux:

- Pour root: copier la clé dans le fichier /root/.ssh/authorized_keys
- Pour un user : /home/user/.ssh/authorized_keys

## 3) Test de connexion
- Pour se connecter, lancer cmd et taper :
```
ssh nomduserveur
```

## 4) Ne plus retaper la passphrase à chaque co:
Powershell:
```
# Démarrer l'agent à chaque boot
Set-Service ssh-agent -StartupType Automatic
Start-Service ssh-agent

# Charger une fois la clé
ssh-add $HOME\.ssh\cle

# Vérifier
ssh-add -l

```

