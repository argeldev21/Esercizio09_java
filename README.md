Codice SQL per definire la struttura delle tabelle e le foreign key:

-- TABELLA UTENTI
CREATE TABLE utenti (
    id_utente INT PRIMARY KEY AUTO_INCREMENT,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    data_registrazione DATE NOT NULL
);

-- TABELLA POSTS
CREATE TABLE posts (
    id_post INT PRIMARY KEY AUTO_INCREMENT,
    utente_id INT NOT NULL,
    contenuto TEXT NOT NULL,
    data_ora DATETIME NOT NULL,
    FOREIGN KEY (utente_id) REFERENCES utenti(id_utente)
);

-- TABELLA COMMENTI
CREATE TABLE commenti (
    id_commento INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    utente_id INT NOT NULL,
    testo TEXT NOT NULL,
    data_ora DATETIME NOT NULL,
    FOREIGN KEY (post_id) REFERENCES post(id_post),
    FOREIGN KEY (utente_id) REFERENCES utenti(id_utente)
);

-- TABELLA LIKE AI POST
CREATE TABLE likes (
    id_like INT PRIMARY KEY AUTO_INCREMENT,
    post_id INT NOT NULL,
    utente_id INT NOT NULL,
    data_ora DATETIME NOT NULL,
    FOREIGN KEY (post_id) REFERENCES post(id_post),
    FOREIGN KEY (utente_id) REFERENCES utenti(id_utente),
    UNIQUE (post_id, utente_id) -- evita like duplicati
);
