# Prime Diet

Aplicativo em Flutter para registrar refeições, acompanhar o total de calorias do dia e controlar o consumo de água.

## Funcionalidades

- Registro de refeições com nome, calorias e foto opcional da galeria.
- Resumo das refeições do dia com o total de calorias.
- Registro de água em incrementos de 250 ml.
- Login com sessão persistente e chat com IA.

## Tecnologias

O aplicativo usa Dart e Flutter na interface, SQLite para armazenar as refeições e SharedPreferences para manter a sessão e o registro de água.

## Como executar

Com o Flutter instalado e um emulador Android aberto ou um dispositivo conectado, execute no terminal:

```bash
git clone https://github.com/igorrafael7/prime-diet.git
cd prime-diet
flutter pub get
flutter run
```

O login e o chat exigem conexão com a internet e dependem da disponibilidade das APIs externas configuradas em `lib/main.dart`.
