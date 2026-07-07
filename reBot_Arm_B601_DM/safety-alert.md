<div className="safety-alert" style={{"background": "rgba(255, 243, 240, 0.55)", "backdropFilter": "blur(12px)", "WebkitBackdropFilter": "blur(12px)", "borderLeft": "4px solid rgba(217, 54, 62, 0.7)", "borderRadius": "8px", "padding": "16px 20px", "margin": "16px 0", "boxShadow": "0 1px 3px rgba(0,0,0,0.06)"}}>
  <div className="safety-alert-icon" style={{"fontSize": "24px", "marginRight": "12px", "opacity": 0.85}}>⚠️</div>
  <div className="safety-alert-content" style={{"color": "rgba(51, 51, 51, 0.9)"}}>
    <strong style={{"color": "rgba(217, 54, 62, 0.9)", "fontSize": "15px"}}>安全警告：运行前请清空机械臂工作空间</strong>
    <p style={{"margin": "8px 0", "fontSize": "14px", "lineHeight": "1.7", "color": "rgba(51, 51, 51, 0.8)"}}>
      在运行任何会驱动机械臂运动的程序前，请务必清空机械臂工作空间范围内的贵重物品、易碎物品、工具、线缆和其他无关物体。调试和运行过程中，人员禁止靠近机械臂运动范围。
    </p>
    <ul style={{"margin": "8px 0", "paddingLeft": "20px", "fontSize": "14px", "lineHeight": "1.8", "color": "rgba(85, 85, 85, 0.8)"}}>
      <li>机械臂上电后，请勿用手触碰关节、电机、连杆、夹爪或末端工具。</li>
      <li>运行校准、遥操作、IK 控制、轨迹控制、重力补偿、MoveIt、LeRobot 数据采集或视觉抓取 Demo 前，请确保机械臂已固定牢靠。</li>
      <li>请保持安全距离，并确保周围人员了解机械臂可能突然运动。</li>
      <li>如出现异常运动、异响、抖动、线缆松动、电源接触不良或通信中断，请立即停止程序并断电检查。</li>
      <li>插拔电机线、CAN 线、USB2CAN / PCAN-USB、XT30 或电源接口前，必须先断开电源。</li>
    </ul>
  </div>
</div>
