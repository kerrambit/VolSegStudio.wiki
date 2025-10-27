# BaseDialogue

The base component is located in ```src/ui/components/common/dialogue/BaseDialogue.tsx```.
It can be used to implement any type of modal/non-modal dialogue window.

## How to use it?

When you want to use dialogue window on your page, initialize it as any other component:
```
<BaseDialogue
                isOpen={isDialogueOpen}
                onClose={() => setIsDialogueOpen(false)}
                title="Info"
                showCloseButton={true}
            >
                <div>
                    <p>This is your custom content inside the dialogue.</p>
                    <p>You can put any React components here!</p>
                    <p>This is your custom content inside the dialogue.</p>
                    <p>You can put any React components here!</p>
                    <p>This is your custom content inside the dialogue.</p>
                    <p>You can put any React components here!</p>
                    <p>This is your custom content inside the dialogue.</p>
                    <p>You can put any React components here!</p>
                    <p>This is your custom content inside the dialogue.</p>
                    <p>You can put any React components here!</p>
                    <p>This is your custom content inside the dialogue.</p>
                    <p>You can put any React components here!</p>
                    <p>This is your custom content inside the dialogue.</p>
                    <p>You can put any React components here!</p>

                    <div style={{ marginTop: "20px" }}>
                        <button onClick={() => setIsDialogueOpen(false)}>
                            Close
                        </button>
                    </div>
                </div>
            </BaseDialogue>
```

The difference is that if the dialogue is shown depends on ```isDialogueOpen``` state:

```
const [isDialogueOpen, setIsDialogueOpen] = useState(false);
```

How you set up the dialogue depends on setting up its props:
```
interface BaseDialogueProps {
    isOpen: boolean;
    onClose: () => void;
    children: ReactNode;
    title?: string;
    showCloseButton?: boolean;
    closeOnBackdropClick?: boolean;
    closeOnEscapeEntered?: boolean;
    width?: string;
    maxWidth?: string;
}
```

<img width="1025" height="796" alt="obrazek" src="https://github.com/user-attachments/assets/10d46749-0ae7-48af-a735-95170bf79c4b" />
