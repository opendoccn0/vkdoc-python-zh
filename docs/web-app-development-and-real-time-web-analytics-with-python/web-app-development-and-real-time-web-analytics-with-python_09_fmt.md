# 9. 基本 Web 应用认证

如果你打算在多个用户之间共享一个 Dash Web 应用，尤其是在组织环境中，请确保充分保护应用安全，并根据用户级别限制某些功能。用户管理和隐私的复杂性因组织和项目而异，差异巨大；因此，不存在通用的用户认证方法。

本章并非规定性指南，而是旨在尽力让你了解基本的 Web 应用用户认证。它通过实现关键的 Python Web 框架（即 `dash_auth` 和 `flask`）来展示基础知识。此外，它还介绍了通过实现 `dash_core_components` 来构建认证输入的方法。最后，它合理地指出了与 Dash Web 应用用户认证相关的重要资源。

## 使用 Dash Auth 进行认证

Dash 库的 `dash_auth` 模块使得 Web 应用认证相对简单。请确保你的环境中已安装 `dash_auth`。要在 Python 环境中安装它，请使用 `pip install dash-auth`。要在 conda 中安装它，请使用 `conda install -c conda-forge dash-auth`。

清单 9-1 构建了一个基本的 Dash Web 应用认证（见图 9-1）。请注意，将用户名和密码存储在 `.py` 文件中并不是实现应用安全的最安全方式；此处仅为演示目的。

![../images/521065_1_En_9_Chapter/521065_1_En_9_Fig1_HTML.png](img/521065_1_En_9_Fig1_HTML.png)

图 9-1 基本认证

```python
import dash
import dash_auth
import dash_html_components as html
user_details = [
["Tshepo", "Tshepo!Password!#$897"]
]
external_stylesheets = ['https://codepen.io/chriddyp/pen/bWLwgP.css']
app = dash.Dash(__name__, external_stylesheets=external_stylesheets)
auth = dash_auth.BasicAuth(
app,
user_details
)
app.layout = html.Div(
[
html.P("登录成功")
],
className = "container")
app.scripts.config.serve_locally = True
if __name__ == '__main__':
app.run_server(debug=False)
```

清单 9-1 Dash 基本认证

图 9-1 显示了一个弹出窗口，要求用户在使用 Web 应用之前输入用户名和密码。

或者，升级到 Dash Enterprise，无需编码即可轻松配置安全功能。在 Plotly 官方网站 ([`https://dash.plotly.com/dash-enterprise`](https://dash.plotly.com/dash-enterprise)) 上了解更多关于 Dash Enterprise 的信息。

## 使用 Flask 进行认证

下一部分演示了通过实现 Flask 库进行基本 Dash Web 应用认证的方法。首先，确保你的环境中已安装 Flask。要在 Python 环境中安装 Flask 库，请使用 `pip install flask`。要在 conda 环境中安装它，请使用 `conda install -c conda-forge flask`。

接下来，创建一个包含用户名和密码的 `.py` 文件，然后构建另一个包含功能（带有输入的表单和用于应用路由的 `get-post` 方法）的文件。

```
user_profile.py
authentication.py
```

清单 9-2 展示了 `user_profile.py` 文件中的代码，其中包含用户名和密码。它使用 `cryptography` 库中的 `Fernet`，通过 `generate_key()` 方法生成一个密钥。接着，它打开一个包含密码的 `.bin` 文件。随后，它加密并解码密码。在 [`https://cryptography.io/en/latest/fernet/`](https://cryptography.io/en/latest/fernet/) 上了解更多关于 `cryptography` 的信息。

```python
import pandas as pd
import io
key = Fernet.generate_key()
fernet_key = Fernet(key)
password_file = r"filepath\password.bin"
with open(password_file, mode='rb') as file:
password = file.read()
encrypted_token = fernet_key.encrypt(password)
decrypted_token = fernet_key.decrypt(encrypted_token)
user_password = decrypted_token.decode()
user_name_file = r"filepath\user__name.bin"
with open(user_name_file, mode='rb') as file:
user_names = file.read()
def users_details():
return user_password, user_names
```

清单 9-2 指定用户名和密码

其他支持密码加密的库，包括 `werkzeug` ([`https://werkzeug.palletsprojects.com/en/2.0.x/utils/#module-werkzeug.security`](https://werkzeug.palletsprojects.com/en/2.0.x/utils/%2523module-werkzeug.security))。请注意，此处使用 `.bin` 文件仅用于演示；最好使用安全的数据库。

清单 9-3 导入了 Flask 以及在 `user_profile.py` 文件中指定为 `users_details` 的函数。接着，它指定了应用路由和用于认证的条件语句。

# 使用 Flask 进行认证

```python
import flask
import dash_html_components as html
import dash_core_components as dcc
from Jupyter_dash import JupyterDash
from user_profile import users_details
user_password, user_names = user_profile()
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
CONTENT_STYLE = {"margin-left": "16rem",
"padding": "0.5rem 0.5rem",
"color": "gray"}
sign_in_form = html.Div([
html.Form([
dcc.Input(placeholder="输入用户名",
name="username",
type="email"),
dcc.Input(placeholder="输入密码",
name="password",
type="password"),
html.Button("登录", type='submit')],
action="/login",
method="post")])
_app_route = ""/""
@app.server.route("/login", methods=["POST"])
def routes():
data = flask.request.form
username = data.get("username")
password = data.get("password")
if username not in user_password.keys() or  user_password[username] != password:
return flask.redirect("/login")
else:
return_sess = flask.redirect(_app_route)
return_sess.set_cookie("custom-auth-session", username)
return return_sess
content = html.Div(id="page-content",
style=CONTENT_STYLE)
app.layout = html.Div([sign_in_form,
content])
app.run_server(mode='external',
dev_tools_ui=False,
dev_tools_props_check=False)
```

## 登录表单

或者，也可以构建一个独立的页面用于登录 Web 应用。代码清单 9-4 在登录页面上创建了一个表单（见图 9-2）。

![../images/521065_1_En_9_Chapter/521065_1_En_9_Fig2_HTML.png](img/521065_1_En_9_Fig2_HTML.png)

图 9-2 登录表单

```python
app = JupyterDash(external_stylesheets = [dbc.themes.MATERIA],
meta_tags = [{"charset":"utf-8",
"name": "viewport",
"content": "width=device-width, initial-scale=1"}])
CONTENT_STYLE = {"margin-left": "16rem",
"padding": "0.5rem 0.5rem",
"color": "gray"}
user_email_input = dbc.FormGroup([
dbc.Label("Email",
html_for = "user-email-input",
width = 4),
dbc.Col([
dbc.Input(type = "email",
id = "user-email-input",
placeholder = "Enter email address")],
width = 8)],
row = True)
user_password_input = dbc.FormGroup([
dbc.Label("Password",
html_for ="user-password-input",
width = 4),
dbc.Col([
dbc.Input(type = "password",
id = "user-password-input",
placeholder = "Enter password")],
width = 8)],
row = True)
sign_in_button = html.Div([
dbc.Button("Login",
color = "primary",
id = "user-login-input")])
remember_password_input = dbc.FormGroup([
dbc.Label("",
html_for = "remember-password-checklist",
width = 2),
dbc.Col([
dbc.Checklist(id = "remember-password-checklist",
options = [{"label": "Remember Password",
"value": 1}],
switch = True )
],
width = 10)],
row = True)
forgot_password = html.Label(["",
html.A("Create an account",
href = "#")])
form = dbc.Form([
dbc.Row([
dbc.Col( [
user_email_input
]
)
]
),
dbc.Row([
dbc.Col(
[
user_password_input
]
)
]
),
dbc.Row([
dbc.Col(
[
remember_password_input
]
)
]
),
dbc.Row([
dbc.Col([], width = 5),
dbc.Col(
[
sign_in_button
]
)
]
)
]
)
sign_in_form = dbc.Card([
dbc.CardBody([
dbc.Row([
dbc.Col(
[
html.H4("Sign in",
style = {"text-align":"center"}),
form
]
)
]
),
html.Br(),
dbc.Row([
dbc.Col(
[
forgot_password
]
)
]
)
]
)
],
style = {"margin-left": "28rem",
"margin-right": "28rem",
"margin-top":"8rem",
"margin-bottom":"8rem",
"padding": "0.5rem 0.5rem",
"background-color": "#FFFFFF"},
className = "card-header")
copyrights = dbc.Card([
dbc.CardBody([
html.Br(),
dbc.Row([
dbc.Col([], width = 5),
dbc.Col(
[
html.P("Copyright © 2021 WorldViewer. All rights reserved.",
style = {"color":"dark"}
)
]
)
]
)
]
)
],
color="light")
sign_in_jumbotron = dbc.Jumbotron(
[
sign_in_form
]
)
content = html.Div(id="page-content",
style = CONTENT_STYLE)
app.layout = html.Div(
[
sign_in_jumbotron,
copyrights,
content
]
)
app.run_server(mode = "external",
dev_tools_ui = False,
dev_tools_props_check = False)
```

图 9-2 展示了用于输入用户名和密码的输入类型，以及一个登录按钮。这些组件可以配置为利用某个用户数据库来触发用户身份验证。

## 在主页上登录

有时，你可能希望将登录表单放在主页上，以便用户更方便地登录到仪表板或 Web 应用的某个部分。代码清单 9-5 在主页上创建了一个登录区域（见图 9-3）。

![../images/521065_1_En_9_Chapter/521065_1_En_9_Fig3_HTML.png](img/521065_1_En_9_Fig3_HTML.png)

图 9-3 在主页上登录

```
app = JupyterDash(external_stylesheets=[dbc.themes.BOOTSTRAP])
user_email_input = dbc.FormGroup([
dbc.Label("Email",
html_for = "user-email-input",
width = 3),
dbc.Col([
dbc.Input(type ="email",
id = "user-email-input",
placeholder = "Enter email")
],
width = 10
)
],
row = True)
user_password_input = dbc.FormGroup([
dbc.Label("Email",
html_for = "user-password-input",
width = 3),
dbc.Col(
[
dbc.Input(type="password",
id="user-password-input",
placeholder="Enter email"
)
],
width = 10
)
],
row = True)
sign_in_button = html.Div(
[
dbc.Button("Login",
color="primary",
id="user-login-input"
)
]
)
login_div = html.Div(
[
dbc.Row(
[
dbc.Col(
[
user_email_input,
]
),
dbc.Col(
[
user_password_input,
sign_in_button]
)
]
)
]
)
navigation_bar_item_1 = dbc.NavItem(
[
dbc.NavLink("Home",
href = "#")
]
)
navigation_bar_item_2 = dbc.NavItem(
[
dbc.NavLink("What We Do",
href = "#")
]
)
navigation_bar_item_3 = dbc.NavItem(
[
dbc.NavLink("Solutions",
href = "#")
]
)
navigation_bar = dbc.NavbarSimple(
children=[navigation_bar_item_1,
navigation_bar_item_2,
navigation_bar_item_3,
login_div],
brand="Worldviewer",
brand_href="#",
sticky="top",
className="mb-5",
color="light")
content = html.Div(id = "page-content")
app.layout = html.Div(
[
navigation_bar,
content
]
)
app.run_server(mode="external",
dev_tools_ui=False,
dev_tools_props_check=False)
```

**Listing 9-5** Login on Home Page

## 结论

本章介绍了使用 Dash 库进行基本身份验证的要点。如需更多安全功能，你可以集成其他 Web API，例如 Auth0 ([`https://auth0.com/authenticate/python/amazon/`](https://auth0.com/authenticate/python/amazon/)) 或 Okta (`https://developer.okta.com/code/python/`)，以及云服务（如 Microsoft Azure、Amazon Web Services 或 IBM Cloud）附带的安全功能。

我建议你了解一下 Dash Enterprise ([`https://plotly.com/dash/authentication/`](https://plotly.com/dash/authentication/))，它使得在 Dash Web 应用中设置安全功能相对容易，无需显式编程。