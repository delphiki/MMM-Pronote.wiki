Exemple de configuration v1 [beta]

Pour ceci utilisez le fichier de configuration de MagicMirror `config.js` pour configurer MMM-Pronote

## Configuration Simple
```js
{
  module: "MMM-Pronote",
  position: "top_center",
  configDeepMerge: true,
  config: {
    debug: false,
    Account: 1,
    Accounts: [
      {
        url: null,
        username: null,
        password: null,
        cas: 'none',
        account: 'student',
        studentNumber: 1, // only for parent account
      }
    ],
  }
},
```

## Configuration entière et détaillée (voir [[Structure de la configuration]])
Cette configuration est la configuration par défaut, si vous ne définissez aucun variable
```js
{
  module: "MMM-Pronote",
  position: "top_center",
  configDeepMerge: true,
  config: {
    debug: false,
    Account: 1,
    Accounts: [
      {
        url: null,
        username: null,
        password: null,
        cas: 'none',
        account: 'student',
        studentNumber: 1, // only for parent account
      }
    ],
    rotateAccount: true,
    updateInterval: "10m",
    PeriodType: "semester",
    Header: {
      displayEstablishmentName: true,
      displayStudentName: true,
      displayStudentClass: true,
      displayAvatar: true // ne fonctionne pas avec le compte parent
    },
    Timetables: {
      displayActual: true,
      displayNextDay: true,
      displayTeacher: true,
      displayRoom: true
    },
    Averages: {
      display : true,
      displayStudent: true,
      displayClass: true
    },
    Marks: {
      display: true,
      searchDays: 7,
      displayAverage: true,
      displayCoeff: true
    },
    Homeworks: {
      display: true,
      searchDays: 7,
      numberDays: 1,
      displayDescription: true,
      displayDone: true
    },
    Absences: {
      display: true,
      searchDays: 7,
      number: 1
    },
    Delays: {
      display: true,
      searchDays: 7,
      number: 1
    },
    Holidays: {
      display: true,
      number: 3
    }
  }
},