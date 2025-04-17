# Insert Separator between child components using React.Children and reduce method

⚠️문제
"어떤 문제가 있었나요"
```tsx
<SplitViewPaneGroup>
  <SplitViewPane>
    <Pane1 />
  </SplitViewPane>
  {/* 여기에 구분선을 들어가야 한다 */}
  {/* 구분선은 구분선 위아래 컴포넌트 정보를 가지고 있어야 한다. */}
  <SplitViewPane>
    <Pane2 />
  </SplitViewPane>
  {/* 여기에 구분선을 자동으로 넣어주고 싶다 */}
  {/* 구분선은 구분선 위아래 컴포넌트 정보를 가지고 있어야 한다. */}
  <SplitViewPane>
    <Pane3 />
  </SplitViewPane>
</SplitViewPaneGroup>;
```

1. `SplitViewPaneGroup` 안에 있는 Pane들 사이에 있어야 한다.
2. 구분선은 위아래 컴포넌트 정보를 가지고 있어야 한다.


💡 해결 방법: React.Children & reduce



