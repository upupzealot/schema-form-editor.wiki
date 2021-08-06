### 分段式输入
<img src="https://github.com/upupzealot/schema-form-editor/wiki/images/components/input-ip/snippeted-input.png" width="480px" style="width: 480px" alt="input-ip-分段式输入" />  

IP 框组件的输入分为四段，每段均可输入 0~255 之间的整数。 
在输入 IP 时，若输入值已经满足了当前分段（例如已经输入了 `26`），此时焦点会自动移到下一分段。  
在输入 IP 时，若已经完成当前分段的输入，也可以按下 <kbd>.</kbd> 将焦点移动到下一分段。  
在删除现有输入时，若已清空当前分段，继续按需按下 <kbd>backspace</kbd> 键，焦点会自动移到上一分段。  
在输入 IP 时，也可以使用 <kbd>tab</kbd> 和 <kbd>shift</kbd>+<kbd>tab</kbd> 前后移动移动焦点。  

### 分段式占位符
<img src="https://github.com/upupzealot/schema-form-editor/wiki/images/components/input-ip/snippeted-placeholder.png" width="480px" style="width: 480px" alt="input-ip-分段式占位符" />  

输入 IP 格式的占位符，如 `192.168.0.1`，占位符会自动分配到对应的分段中。  
输入其他用 `.` 分隔成四段的字符串，如 `0~255.0~255.0~255.0~255` 也有类似的效果。  

### 内置校验规则
<img src="https://github.com/upupzealot/schema-form-editor/wiki/images/components/input-ip/component-validator.png" width="320px" style="width: 320px" alt="input-ip-内置校验规则" />  

IP 框组件提供内置的 IPv4 格式校验规则，可以在新增校验规则时通过【新增函数校验】->【预设函数】中选用。
