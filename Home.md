Welcome to the huochetou wiki!
how to use https://docs.railway.app/

入门
Railway 是一个部署平台，您可以在其中配置基础设施，在本地使用该基础设施进行开发，然后部署到云中。

在本指南中，我们将使用模板部署一个运行[NextJS](https://nextjs.org/docs/getting-started)和[Prisma](https://www.prisma.io/docs/)的简单待办事项应用程序。


指南正在构建的内容预览
我们将通过以下 3 个步骤让您快速启动并运行：

从模板创建项目
在本地开发项目
部署到云端
您将需要[Node](https://nodejs.org/en/download/)在本地运行该项目。你需要在你的机器上安装 Node 或[Homebrew](https://brew.sh/)来安装 Railway CLI。我们将在本地使用[Yarn](https://yarnpkg.com/)作为示例。

创建项目
首先，为了部署 NextJS Prisma 模板，我们将创建一个新[项目](https://docs.railway.app/develop/projects)。

Railway 提供了一个 Command Palette，它公开了一个人可以在平台上执行的所有操作。我们将使用此菜单来创建我们的项目。

按 Command + K 组合键并键入“新建项目”。


命令 K 在行动
在菜单的选项列表下，选择“部署模板”。

部署下一个 JS Prisma 模板
Railway 提供 50 多种模板，从博客到自托管应用程序。使用右上角的搜索栏并输入NextJS Prisma。


部署模板
单击NextJS Prisma模板以部署它。

Railway 要求您有一个有效的 GitHub 帐户链接以部署模板。如果没有与您的铁路账户关联的账户，系统将提示您关联一个账户。

让我们使用 Deploy 菜单中的默认设置，然后单击 deploy 按钮。

当您单击部署时，Railway 将使用NextJS Prisma模板作为链接的 GitHub 帐户上的源创建一个存储库，并在项目创建后启动初始部署。

创建项目后，您将登陆项目仪表板。

这是你的任务控制。您的项目的基础设施、[环境](https://docs.railway.app/develop/environments)和[部署](https://docs.railway.app/deploy/deployments)都在这里进行控制。

您应该在项目仪表板中看到一个[Postgres 插件](https://docs.railway.app/plugins/postgresql)，我们使用它来将我们的待办事项保存在应用程序中。

恭喜！初始部署完成后，您的 Web 服务器几乎准备就绪。您现在需要做的就是[生成一个域](https://docs.railway.app/deploy/exposing-your-app)

添加服务域截图
执行此操作后，单击部署并导航到您的部署以查看应用程序。在下一步中，我们将个性化您的新网络应用程序。

本地开发
到目前为止，Railway 启动了一个 Postgres 实例和一个 Web 服务器，提供了部署时所需的所有变量。我们将在本地连接到同一个 Postgres 实例，以帮助我们开发应用程序。

让我们从克隆您在计算机上创建的存储库开始。

（提示：您可以使用命令面板从部署窗格直接导航到项目的存储库。）

安装并链接 CLI
Railway CLI 将您的代码连接到您的基础设施。

使用[Brew](https://brew.sh/)、[NPM](https://www.npmjs.com/package/@railway/cli)或[Scoop](https://docs.railway.app/develop/cli#install)安装：

（注意：Brew 在 M1 Mac 上效果最佳。）

brew install railway
或者

npm i -g @railway/cli
通过运行登录命令登录到您的帐户。

railway login
然后，当您位于项目目录中时，使用以下命令将您的存储库链接到模板项目。

railway link

通过 CLI 链接项目
railway link当您在本地运行开发命令时，使 Railway CLI 了解项目变量。我们将在下一节中深入探讨。

运行和开发您的应用程序
在本地开发时，您可能需要环境变量来存储敏感的连接字符串。每当您运行以下命令时，Railway 都会提供这些变量。

railway run <cmd>
[我们将在您当前的 Railway环境](https://docs.railway.app/develop/environments)中注入所有环境变量 。这允许您的应用程序利用您的插件和您希望设置的任何环境变量。

通过运行以下命令在本地安装项目依赖项。

yarn
我们的代码需要 Postgres DB 连接变量来在本地保留待办事项，railway run这使得这成为可能。像这样通过 CLI 使用 Railway 提供的环境变量启动开发服务器。

railway run yarn dev

本地开发
让我们对我们的应用程序做一个微小的改变，看看是否一切正常。在您选择的文本编辑器中打开src/pages/index.tsx并将<h1>JSX 标记的第 79 行更改为以下字符串。

<h1 className={styles.title}>My Todos</h1>
如果您在本地运行开发服务器，您将看到更改。也可以随意更改项目中的任何内容！我们不能阻止你。

完成后，保存文件。在下一步中，我们将向您展示部署更改是多么容易。

部署
要部署当前目录，请运行以下命令。确保您位于终端的项目根目录中。

railway up

铁路在行动
这将使用当前项目和环境创建[部署。](https://docs.railway.app/deploy/railway-up)单击返回的链接以查看构建和部署日志。

对于基于 GitHub 存储库（如模板）的项目，会自动启用[自动部署。](https://docs.railway.app/deploy/deployments#deploy-triggers)在主分支上提交会触发重新部署。您还可以为在 GitHub Repos 中创建的 PR 启用临时部署环境。

部署完成后，您可以在部署的 URL 上看到新的部署。如果您在本地开发时添加了待办事项，您应该会在部署中实时看到它们。在一个适当的项目中，您将启用多个环境来隔离您的生产环境。


应用程序从本地部署到生产环境
这仅仅是个开始，本指南中还有许多我们尚未涵盖的功能，我们将在下一步中触及。

关闭
Railway 旨在成为开发、部署和诊断应用程序问题的最简单方法。铁路提供了值得探索的附加功能。

Railway 让您可以为 PR/测试创建并行的、相同的环境。
Railway 通过其基于使用的定价和每个项目中包含的指标仪表板，让您可以根据需要运行尽可能多（或尽可能少）的计算。
将团队成员添加到您的项目就像向他们发送邀请链接一样简单。
Railway 支持任何规模的项目，您可以将其他服务部署到同一项目或部署 monorepo 的子目录。
随着项目的扩展，Railway 通过支持每个项目、团队和自动缩放的多个成员来与您一起扩展 - 让您专注于重要的事情：您的代码。

快乐的建筑！

加入社区
[与铁路成员聊天，提出问题，并在我们的社区 Discord](https://discord.gg/xAm2w6g)中与其他建设者一起闲逛！我们很想拥有你。