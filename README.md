# Ansible Role: role/setup_paragen

## Trademarks

* Linuxは、Linus Torvalds氏の米国およびその他の国における登録商標または商標です。
* RedHat、RHEL、CentOSは、Red Hat, Inc.の米国およびその他の国における登録商標または商標です。
* Windows、PowerShellは、Microsoft Corporation の米国およびその他の国における登録商標または商標です。
* Ansibleは、Red Hat, Inc.の米国およびその他の国における登録商標または商標です。
* pythonは、Python Software Foundationの登録商標または商標です。
* NECは、日本電気株式会社の登録商標または商標です。
* その他、本ロールのコード、ファイルに記載されている会社名および製品名は、各社の登録商標または商標です。

## Description

本ロールではパラメータ生成共通部品を指定したAnsibleサーバーにインストールします。

パラメータ生成共通部品とは、収集ロールを利用するために必要となるモジュールで以下機能を有します。
1. 構築済みサーバーから収集した設定情報から必要な値を抽出する
2. 抽出した値をパラメータ変数とマッピング（Key/Value）する
3. マッピングしたパラメータをYAML形式で出力する

### Notes

AnsibleサーバーにPython3を両方ともインストールしている環境で本Roleを利用してインストールすると、ansibleが動作するPythonとパラメータ生成共通部品インストール先Pythonが食い違ってしまい、正しく動作しない場合があります  
上記のような環境では本Roleでインストール後、以下の方法で正しくパラメータ共通部品がインストールされているかご確認ください  

* インストール状況確認手順  
1. ansible --version を実行し、ansibleが動作しているPythonがPython3を確認する  
2. pip3 listを実行し、parametergenerateパッケージが存在することを確認する  
3. ansibleが動作しているPythonパッケージにparametergenerateが存在しなかった場合、以下の手動インストール手順でインストールを行ってください  

* 手動インストール手順  
1. Ansibleサーバーでカレントフォルダを以下に移動  
   <setup_paragenロールフォルダ>/files/  
2. 以下コマンドを実行（既に存在している場合は上書きコピー）  
    sudo mkdir -p /usr/share/ansible/plugins/action/  
    sudo cp action_plugins/parameter_generate.py /usr/share/ansible/plugins/action/parameter_generate.py  
3. オンラインの場合、以下コマンドを実行
    
    sudo pip3 install parametergenerate/  
4. オフラインの場合、以下コマンドを実行
    
    sudo pip3 install parametergenerate/ --no-index --find-links=../../../packages/ -r ../../../requirement.txt

## Supports

パラメータ生成共通部品は以下環境での動作をサポートします。

- Ansibleサーバー（本ロールのインストール先）
  - Linux系OS（AlmaLinux8.10）
    * Ansible バージョン 2.18.0 以上 (動作確認バージョン [core 2.18.1])
    * Python バージョン 3.12以上  (動作確認バージョン 3.12.1)
- 対象ホスト側（パラメータ生成共通部品の解析対象）
  - 利用する収集ロールに準拠します

## Requirements

* 本ロールではインストール先にあらかじめAnsibleがインストールされている必要があります。
* 本ロールはインストール先のsudo実行権限を持つユーザーで実行する必要があります。

## Role Variables

無し

## Dependencies

無し

## Example

* Playbook
    ```
    ---
    - hosts: local
      become: yes
      roles:
        - setup_paragen
    ```
* Inventory
    ```
    [local]
    localhost
    
    [local:vars]
    ansible_python_interpreter=/usr/bin/python3
    ansible_become_pass=<sudoパスワード>
    ```
    
* Command
    ```
    ansible-playbook -c local -i <Inventory> <Playbook>
    ```

## License
 
Apache License 2.0
 
本ソフトウェアは、以下のオープンソースソフトウェアを利用しています。
各ソフトウェアのライセンス条件に従って利用してください。
 
### chardet-3.0.4
 
* ライセンス：GNU Lesser General Public License v2 or later (LGPLv2+) (LGPL)
* 著作権情報およびライセンス条文：
　chardet の著作権情報およびLGPLライセンス条文は、本ソフトウェアに同梱されているpackages/LICENSEファイルを参照ください。
* ソースコードの入手先：
　LGPLライセンスの要件に基づき、chardet のソースコードは以下のPyPIプロジェクトページから入手可能です。
https://pypi.org/project/chardet/3.0.4/
　利用者は提供されたchardetライブラリを、自らの責任において改変したchardetと置換して使用する権利を有します。

## Author Information

None

