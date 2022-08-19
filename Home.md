# warikanのWiki

## frontend

## backend

### 環境構築

#### 参考
- https://zenn.dev/chida/articles/882d9fb1d71fa1
- https://qiita.com/notakaos/items/85fd2f5c549f247585b1

#### 手順
1. `yarn init`
2. `yarn add express`
3. `yarn add -D typescript @types/node ts-node @types/express nodemon`
4. `npx tsc --init`
5. `yarn add -D eslint @typescript-eslint/parser @typescript-eslint/eslint-plugin`
6. `yarn add -D prettier eslint-config-prettier`
7. `npx eslint --init`
```
You can also run this command directly using 'npm init @eslint/config'.
✔ How would you like to use ESLint? · problems
✔ What type of modules does your project use? · esm
✔ Which framework does your project use? · none
✔ Does your project use TypeScript? · No / Yes
✔ Where does your code run? · node
✔ What format do you want your config file to be in? · JSON
The config that you've selected requires the following dependencies:

@typescript-eslint/eslint-plugin@latest @typescript-eslint/parser@latest
✔ Would you like to install them now? · No / Yes
✔ Which package manager do you want to use? · yarn
```

8. ルートに.vscodeと.vscode/settings.jsonを作成
```json:settings.json
{
    "editor.codeActionsOnSave": {
        "source.fixAll.eslint": true
    },
    "editor.defaultFormatter": "esbenp.prettier-vscode",
    "editor.formatOnSave": true
}
```

9. ルートにindex.tsを作成
```ts:index.ts
import express, { Application, Request, Response } from 'express'

const app: Application = express()
const PORT = 3000

app.use(express.json())
app.use(express.urlencoded({ extended: true }))

app.get('/', async (_req: Request, res: Response) => {
  return res.status(200).send({
    message: 'Hello World!',
  })
})

try {
  app.listen(PORT, () => {
    console.log(`dev server running at: http://localhost:${PORT}/`)
  })
} catch (e) {
  if (e instanceof Error) {
    console.error(e.message)
  }
}
```

10. package.jsonに記述を追加
```json:package.json
  "scripts": {
    "dev": "nodemon index.ts"
  },
```

11. .prettierrcを作成
```json
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 120
}
```

12. `yarn add mongoose dotenv`

### はまったところ
- mongoDBでコレクション名に単数形を使うと自動的に複数形の英語に変換されるみたい