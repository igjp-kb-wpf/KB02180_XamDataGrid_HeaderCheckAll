# XamDataGrid のヘッダーにチェックボックスを配置して、行一括チェックOn/Off

XamDataGrid のヘッダーにチェックボックスを置いて、行のチェックを一括でオン・オフするサンプルです。
`LabelPresenter` の `ControlTemplate` を上書きして、ヘッダーに `CheckBox` を追加します。
このチェックボックスは ViewModel の `IsAllSelected` にバインドしてあり、`IsAllSelected` を設定すると、全データの `Check` プロパティに同じ値が入ります。

詳しい解説は、KB 記事「[XamDataGrid のヘッダーにチェックボックスを配置して、行一括チェックOn/Off](https://kb.jp.infragistics.com/?p=2180)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDataGrid_CheckAll/MainWindow.xaml): `LabelPresenter` 用の `Style` (`SelectAllLabelStyle`) で、テンプレートにヘッダー用の `CheckBox` を追加し、`CheckBoxField` (Check) の `LabelPresenterStyle` に割り当てています。
- [MainWindow.xaml.cs](XamDataGrid_CheckAll/MainWindow.xaml.cs): `ViewModel` の `IsAllSelected` が、全データの `Check` を更新します。

## 実行方法

Visual Studio でソリューション `XamDataGrid_CheckAll.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.6.1 で、Infragistics WPF 19.2 のアセンブリ (`InfragisticsWPF4.*`) を参照しています。Infragistics のアセンブリはリポジトリに含めていないため、Ultimate UI for WPF をインストールするなどして、参照を解決してください。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
