MATLAB Code – Structural Monitoring & Predictive Maintenance

clc;
clear;

% Parameters
vibration_limit = 5;  % mm/s
time = 1:100;

% Simulated vibration data
vibration = 3 + rand(1,100)*4;

% Plot vibration
figure;
plot(time, vibration, 'b', 'LineWidth', 1.5);
hold on;
yline(vibration_limit, 'r--', 'Threshold');
xlabel('Time');
ylabel('Vibration (mm/s)');
title('Windmill Structural Health Monitoring');
grid on;

% Fault detection
fault_indices = vibration > vibration_limit;
plot(time(fault_indices), vibration(fault_indices), 'ro');

% Display status
if any(fault_indices)
    disp('Warning: Structural anomaly detected. Maintenance required.');
else
    disp('Windmill operating within safe limits.');
end

Output:
Warning: Structural anomaly detected. Maintenance required.
