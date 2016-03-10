# Adding custom operators
    // custom operator for commenting
    // (similar to commentary by Tim Pope)

    require(['nbextensions/vim_binding/vim_binding'],
    function() {
        CodeMirror.Vim.defineOperator("comment_op", function(cm, args, ranges) {
            var from = ranges[0].anchor.line, to = ranges[0].anchor.line;
            cm.toggleComment(from, to);
        });
        CodeMirror.Vim.mapCommand("gc", "operator", "comment_op", {});

        // How to provide gcc mapping to toggle comment on current line? These don't seem to work.
        // CodeMirror.Vim.mapCommand("gcc", "operator", "comment_op", {context: "normal"});
        // CodeMirror.Vim.map("gcc", "gcl", "normal");
        // CodeMirror.Vim.map("gcc", "Vgc", "normal");
    });
