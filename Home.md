# Диаграмма классов для клиента

## Network
- pInstance: static Network*
- tcpInstance: static QTcpSocket*
- destroyer: static NetworkDestroyer

+ getInstance(): static Network*
+ doRequest(QVariantMap): QJsonObject
- initTCP(): void

## AuthWindow
- Ui::AuthWindow *ui
- MainWindow *mWindow

+ on_pushButton_clicked(): void
+ on_ChangeModeButton_clicked(): void

## MainWindow
- Ui::MainWindow *ui
- TaskForm *tWindow

+ update_data(): bool
+ openTask(QVariantMap): void
+ on_task1_clicked(): void
+ on_task2_clicked(): void
+ on_task3_clicked(): void
+ on_task4_clicked(): void
+ on_account_exit_triggered(): void

## TeacherWindow
- Ui::TeacherWindow *ui

+ UpdateWindow(): void
+ on_action_triggered(): void

## TaskForm
- Ui::TaskForm *ui
- int taskId

+ initTask(QString, int): void
+ on_TryButton_clicked(): void
+ on_LoseButton_clicked(): void

## ClientFunctions
+ login(...): bool
+ register_account(...): bool
+ getStat(...): QString
+ getAllStat(...): QJsonArray
+ getTask(...): QVariantMap
+ checkTask(...): bool
+ save_setting(...): bool
+ load_setting(...): QString
+ reset_settings(...): bool