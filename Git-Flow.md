## 分支命名規則

- `main`：主分支，用於發佈正式的穩定版本。
- `develop`：開發分支，用於整合各個功能分支的開發成果。
- `feature/<feature-name>`：功能分支，用於開發新功能。
- `bugfix/<bugfix-name>`：修復分支，用於修復錯誤或問題。
- `hotfix/<hotfix-name>`：緊急修復分支，用於緊急修復發佈版本的錯誤。

### Feature branches
從以下分支分支出：
`develop`
必須合併回以下分支：
`develop`
分支命名規範：
anything except `main`, `develop`, `release-*`, `bugfix-*`, or `hotfix-*`

創建一個開發功能分支
```
$ git checkout -b myfeature develop
```

已完成的功能先在本地與 develop 解決完衝突再推到遠端
```

$ git pull origin develop
$ push --set-upstream origin <myfeature>

```

### Release branches
從以下分支分支出：
`develop`
必須合併回以下分支：
`develop` and `master`
分支命名規範：
`release-*`

創建一個發布分支
```
$ git checkout -b release-1.2 develop
```

發布分支的狀態準備好時：進行標記 （tag）
```
$ git tag -a 1.2

```

### Hotfix branches 
從以下分支分支出：
`main`
必須合併回以下分支：
`develop` and `main`
分支命名規範：
`hotfix-*`

***


## 開發流程

在這個專案中，我們遵循以下開發流程：

1. 從 `develop` 分支切出一個新的功能分支，從 `main`分支切出一個新的修復分支。
2. 在功能分支或修復分支上進行開發和修改。
3. 確保代碼正確且通過測試。
4. 合併功能分支或修復分支到 `develop` 分支。
5. 發的 PR 可以在後面加註對應 issue number
6. 定期將 `develop` 分支合併到 `master` 分支，並發佈新的正式版本。

請記得在進行任何分支操作之前，先更新本地的遠端分支，以確保最新的變更同步到本地。