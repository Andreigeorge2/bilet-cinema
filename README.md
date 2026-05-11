# 🎬 BiletCinema - Python OOP Project

Proiect practic pentru învățarea conceptelor de OOP în Python.

## 📋 Descriere

O clasă `BiletCinema` care simulează gestionarea biletelor de cinema,
inclusiv calculul prețului final cu reducere pentru studenți și TVA.

## ✨ Concepte folosite

- Clase și obiecte
- Atribute de instanță vs atribute de clasă
- Metode de instanță (`descriere`, `total`, `schimba_sala`)
- `@staticmethod` pentru validări (`valideaza_sala`)
- `@classmethod` pentru constructori alternativi (`from_string`)
- Moștenire (`Bilet3D` extinde `BiletCinema`)
- Method override

## 🚀 Cum rulezi

```bash
python bilet_cinema.py
```

## 📝 Exemplu de utilizare

```python
# Bilet normal
bilet = BiletCinema("Dune", 5, 35)
print(bilet.total())          # 41.65
bilet.descriere()             # Dune - sala 5 - 41.65 lei

# Bilet pentru student
bilet_redus = BiletCinema("Inception", 3, 30, redus=True)
print(bilet_redus.total())    # 17.85

# Creare din string
bilet2 = BiletCinema.from_string("Avatar,7,40,S")

# Bilet 3D
bilet_3d = Bilet3D("Top Gun", 5, 35)
print(bilet_3d.total())       # 47.60
```

## 🎯 Status

În dezvoltare - parte din procesul de învățare Python OOP.

## 👤 Autor

Andrei - aspiring Python developer