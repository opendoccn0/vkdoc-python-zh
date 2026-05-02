# 如果钩子程序以成功状态退出，则事务将被提交；但如果以失败状态（非零）退出，则事务将被中止，不会发生提交，并将标准错误返回给客户端。钩子程序可以使用 'svnlook' 工具来帮助它检查事务。

#

IGNORE='[^\/]+/(?!thirdparty)/.+'

ADDR='dev@sample.org'

/Users/svn/bin/whitespace_check "$REPOS" "$TXN" "$IGNORE" || exit 1

/Users/svn/bin/syntax_check "$REPOS" "$TXN" "$IGNORE" || exit 1

/Users/svn/bin/length_check "$REPOS" "$TXN" "$IGNORE" || exit 1

/Users/svn/bin/complexity_check "$REPOS" "$TXN" "$IGNORE" -m $ADDR

/Users/svn/bin/lint_check "$REPOS" "$TXN" "$IGNORE" -m $ADDR

