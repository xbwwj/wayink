# wayink

Ink support for Linux Wayland.

> This is also known as:
>
> - Scribble on iPadOS
> - Stylus Handwriting on Android
> - Inking on Windows

## Roadmap & philosophy

### Protocols

There are several steps to evolve.

1. [ ] Popup stage:
   
   Wayland protocols (text-input-v3, input-method-v2) has not yet support advanced text input methods.

   So advanced features like text deleting or selection does not work natively.

   The popup can be created with one of following logic:

   1. trigger an selection layer shell (like slurp) on ime activate, allow the user to drag and drop an input area (preferred)
   2. ime position heuristic and floating, an overlay that covers a region inferred from cursor rect (bad for rtl langs, and floating is distraction)

   When protocol is mature, this can also become legacy support for unsupported-compositors compositors.

   - Workaround:
     
     use at-spi to get shape of current focused input

2. [ ] Draft Protocol stage:

   Draft two new protocol, namely text-input-ink (like ScribbleDelegate on iPad), and input-method-ink. This should be easy on protocol side as compositor simply contract the implementation out to IME programs.

   This will allow advanced features like selection and deletion.

   To make this work, we have to patch many softwares to support:

   1. compositors: Sway, Niri, GNOME, KDE (and DDE/UKUI/cosmic, but low prior)
   2. UI toolkits: GTK, QT, electron/tauri, egui/iced/bevy
   3. Popular softwares:
      - browsers: chromium, firefox
      - terminals: foot, alacritty, kitty, ghostty, gnome-, kconsole
      - IDE: vscode, zed
      - terminal apps may be a bit more complex as we need design new escape sequence (text-editing) for communation between TUI and terminal
        - but some heuritic can be add like arrow key, for shell mode, and heuristic for raw mode, app specific
        - may reuse some protocol from xterm/kitty?
          - control chars? delete, backspace, c1, register text area, goto and delete n count.
        - how to define text area? e.g. line numbers regions are not text area, nvim normal mode is not text area

   Social media promotion should happen when this stage is implemented (record some videos perhaps?). This can arouse more use cases and polish protocl.

3. [ ] Native Protocol stage:

   After a period of experimentation, we can submit this protocol to the official wayland protocol groups.

   If it is accepted, upstream patches to softwares.

4. [ ] Think of more.
   
   Apple's scribble is impressive and inspiring. But can we achieve more with the tremendous open source community? For example, LaTeX and math formula input, or any other customization logic (e.g. Lean4 code in IDE, how to negotiate; rich text editors?; and macro/command in nvim/vscode?)? How to incorporate these into the protocol?

   - learn from and avoid problems in iPad Scribble.
   - decoration: ssd and csd opt

### Language support

1. use onnxruntime
2. firstly hard code a ascii only model (control chars arrows?)
3. make extensible with rquickjs and webnn to support more complex usage: like CJK, macro/control etc.

### Misc

Ideas attractive but not sure should be in this project.

- Global annotation support? for sticky note and save ideas. layershell top or specialized layer
- Global interaction outside text input? e.g. lasso a text/image translate?
  - adhoc ui element on ink layer, being interactive, local AI integration
    - e.g. an arrow toward file, create a pipeline from drawing, animation on arrow to show progress.
    - inspiration from android AppFunctions: but more bound to UI element,
    - may be aria like labels
    - also inspiration from googlebook cursor context, different ui toolkit
  - may take inspiration from said googlebook

- multi-modal: evolve into `wayime` which support all of ink/keyboard/voice/gesture.

## The chance

Why tablet handwriting matters?

1. Many tablets are perchased during epidemic (at least in China, for online course purpose)
2. Users are already accustomed to scribble features on iPad. this feature is non surprising.
3. Achieve more fluent and fancy linux desktop experience and poach users from Windows/macOS.
4. support pure tablet usage like Surface (which i may purchase one)
   - and this may be a step toward mobile linux (many foldable phones in 2026 add pen back, e.g. Galaxy S26 Ultra, Oppo Find N6, and said iPhone Ultra)
   - also support vnc/waypipe from these iPad tablet devices
5. office support. ai and interactions
6. romanization-based IME is still slow to use for CJK input, and voice input does not cover every case: (e.g. slience required), and sketch can convey more information than voice.
