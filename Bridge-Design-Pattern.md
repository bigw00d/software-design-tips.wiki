## example

### class diagram(bad example)
![bad bridge example1](https://github.com/bigw00d/software-design/blob/master/img/bad_example_bridge_classes.png)

### class diagram with bridge pattern
![good bridge example1](https://github.com/bigw00d/software-design/blob/master/img/example_bridge_classes.png)

### code
```
class Program
{
    static void Main(string[] args)
    {
        PC pc_win = new PC(new Windows());
        PC pc_linux = new PC(new Linux());

        InternetPC npc_win = new InternetPC(new Windows());
        InternetPC npc_linux = new InternetPC(new Linux());

        pc_win.accessFile();  // -> inputCommand()
        pc_linux.accessFile();

        npc_win.accessInternet();  // -> inputCommand()
        npc_linux.accessInternet();
    }
}
```
