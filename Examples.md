# Commands
```clojure
(def cmd-a (cmd
             ;You can use lambda as executor
             :executor (fn [^CommandSource src, args]
                         (send-message src (format "It is A child! With id %s" (:id args))))
             :permission "testcmd.exec.child.a"
             ;Declare vector of arguments template for command, you can use complex template, see below
             ;Later you will be able to access passing arguments via similar keyword, :id in this case
             :arguments [(string-arg "id")]
             :description "Just a child command A"))

(defn cmd-b-executor
  [src args]
  (send-message src (format "It is B child! With id %s" (:id args))))

(def cmd-b (cmd 
             ;or even define separate function
             :executor cmd-b-executor
             :permission "testcmd.exec.child.b"
             :arguments [(string-arg "id")]
             :description "Just a child command B"))

(def cmd-c (cmd
             ;or even shorthand lambda
             :executor #(send-message src (format "It is C child! With id %s" (:id args)))
             :permission "testcmd.exec.child.c"
             :arguments [(string-arg "id")]
             :description "Just a child command C"))

(def-cmd
  ;Vector of string aliases
  :aliases ["test" "tst"]
  ;String permission that command will check
  :permission "testcmd.exec"
  ;Children map (or you can define executor instead, children or executor MUST be defined in command)
  :children {;Vector of aliases then another command, you always can inline it, but it will looks ugly
             ["a"]      cmd-a
             ["b" "bb"] cmd-b
             ["c"]      cmd-c}
  ;Desription for your command
  :description "Just test command"
  ;And extended description for /help
  :extended-description "And it's extended description")

;example of complex args
(def complex-args
  [(player-arg "player")
   (string-arg "item")
   (optional-weak-arg "amount" 1)])
```

You can use `to-text` function or just make formatting with `&` sign, it can be applied to args and descriptions