# ✅ Todo Animated

Item de lista de tarefas com **animações e gestos** em React Native, explorando o que dá para fazer com Reanimated e Moti.

## O que tem

- Checkbox animado ao marcar e desmarcar a tarefa
- Texto da tarefa com animação de "riscado" ao concluir
- **Arrastar para o lado** (swipe) para remover
- Edição do texto direto no item
- Alternância entre **tema claro e escuro**
- Navegação com Drawer (React Navigation)

## Tecnologias

- React Native + Expo
- TypeScript
- **React Native Reanimated** + **Moti** (animações)
- **React Native Gesture Handler** (gestos)
- NativeBase (UI e tema claro/escuro)
- React Navigation (Drawer)

## Estrutura

```
src/
├── components/   # task-item, animated-task-label, swipable-view, theme-toggle
├── screens/      # main, about
├── theme.ts
└── utils/
```

## Como rodar

```bash
yarn
npx expo start
```
