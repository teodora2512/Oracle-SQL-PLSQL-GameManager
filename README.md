# Database Management System for Game Competitions (Oracle SQL / PL-SQL)

[![Database](https://img.shields.io/badge/Database-Oracle%20SQL-red.svg)](#)
[![Logic](https://img.shields.io/badge/Logic-PL%2FSQL-orange.svg)](#)
[![Academic](https://img.shields.io/badge/UPT-Automatic%C4%83%20%C8%99i%20Calculatoare-blue.svg)](#)

## 📌 Descriere Proiect
Acest proiect implementează o soluție completă de baze de date relaționale pentru gestionarea competițiilor și meciurilor între jucători (ex: șah, table, tenis). Sistemul acoperă întregul ciclu de dezvoltare: de la proiectarea logică și normalizarea tabelelor, până la implementarea mecanismelor de integritate și a rapoartelor analitice avansate.

Proiectul a fost dezvoltat în cadrul Facultății de **Automatică și Calculatoare, UPT**, disciplina Baze de Date.

## 🏗️ Arhitectura Sistemului
Baza de date este structurată pe două tabele principale interconectate prin relații de tip *One-to-Many*:

* **Tabela `Jucatori`**: Administrează profilurile utilizatorilor (ID, Nume, Data Înscrierii, Data Nașterii).
* **Tabela `Joc`**: Gestionează sesiunile de joc, incluzând participanții (`Foreign Keys`), scorurile, numărul de partide și cronologia meciului.

### Principii de Integritate Aplicatate:
* **Constrângeri (Constraints):** `PRIMARY KEY`, `FOREIGN KEY`, `CHECK` (pentru limitarea valorilor ID-urilor și a numărului de partide), `DEFAULT` și `NOT NULL`.
* **Normalizarea Datelor:** Structură optimizată pentru a minimiza redundanța.

## 🚀 Funcționalități PL/SQL Implementate

### 1. Validare Automată prin Triggere
Sistemul utilizează triggere de tip `BEFORE INSERT OR UPDATE` pentru a impune reguli de business stricte:
* Prevenirea datelor în viitor pentru înscrieri sau nașteri.
* Validarea cronologică a jocurilor (Data început trebuie să fie anterioară Datei sfârșit).
* **Trigger Automat pentru Finalizare:** Setarea automată a învingătorului și a datei de sfârșit atunci când numărul de partide jucate atinge pragul stabilit.

### 2. Proceduri și Funcții Stocate
* **`joc_nou`**: Procedură pentru crearea securizată a meciurilor, incluzând validarea parității numărului de partide (condiție de business).
* **`Castigator`**: Funcție care determină dinamic rezultatul unui jucător într-un meci specific.
* **`Categorie_varsta`**: Funcție de segmentare a jucătorilor pe categorii demografice (<10, 10-18, 18-40, 40-50, >50 ani).

## 📊 Analiză și Raportare (Complex Queries)
Sistemul generează rapoarte avansate utilizând tehnici de interogare performante:
* **Agregări complexe:** Identificarea celui mai bun jucător pe categorii de vârstă.
* **Analiză de participare:** Utilizarea `UNION ALL` și `GROUP BY` pentru a identifica jucătorii cu cele mai multe apariții în sistem.
* **Raportare temporala:** Calcularea duratei jocurilor în ore și filtrarea meciurilor încheiate într-un interval calendaristic specific.

## 🔧 Cum se rulează
1.  Executați scriptul de creare a tabelelor (`CREATE TABLE`).
2.  Compilați Triggerele, Funcțiile și Procedura stocată.
3.  Populați baza de date folosind comenzile de `INSERT` furnizate.
4.  Rulați interogările de test pentru a valida rapoartele.

---
© 2025 - Proiect dezvoltat de **Oțelariu Teodora**