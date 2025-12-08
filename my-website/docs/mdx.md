---
title: MDX
sidebar_position: 3
---


export const Tag = ({children, color}) => (
  <span 
    style={{
      backgroundColor:color,  
      border: '2px solid #01579b',  
      borderRadius: '4px',
      padding: '4px 8px',
      fontWeight: 'bold',
      color:"green"
    }}
  >
    {children}
  </span>
);

<Tag color="pink">Important</Tag>
