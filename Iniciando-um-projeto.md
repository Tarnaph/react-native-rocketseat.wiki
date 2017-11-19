
## **Verifique esta instalado o cli**
`yarn global add react-native-cli`

## Iniciar um novo projeto
`react-native init projeto`

## Instalando Reactotron
`yarn add reactotron-react-native --dev`

#### Crie uma pasta chamada config com ReactotronConfig.js

    import Reactotron from 'reactotron-react-native';
    const tron = Reactotron
      .configure()
      .useReactNative()
      .connect();
    console.tron = tron;

#### No arquivo app.js
`import './config/ReactotronConfig';`

## Eslint
**No sublimetext instale:**
**SublimeLinter,**
**SublimeLinter-contrib-eslint,**
**ESLint**

#### Descubra os pacotes recomendados
  `npm info "eslint-config-airbnb@latest" peerDependencies`
##### Cole nas devDependencies em package.json
  `yarn install`
#### Pacotes
	yarn global add --dev babel-eslint eslint-config-airbnb eslint-plugin-react-native
        ou instale todos*:
	yarn global add --dev eslint eslint-config-airbnb eslint-plugin-jsx-a11y eslint-plugin-react-native eslint-plugin-import babel-eslint eslint-plugin-react

#### Crie .eslintrc
    {
        "parser": "babel-eslint",
        "env": {
            "browser": true,
            "jest": true
        },
        "plugins": [
            "react-native",
            "jsx-a11y",
            "import"
        ],
        "extends": [
            "airbnb",
            "plugin:react-native/all"
        ],
        "rules": {
            "react/jsx-filename-extension": ["error", {"extensions": [".js", ".jsx"] }],
            "global-require": "off",
            "no-console": "off",
            "import/prefer-default-export": "off"
        },
        "globals": {
            "__DEV__": true
        }
    }

## PropTypes

`yarn add prop-types`
`import PropTypes from 'prop-types';`

----------------