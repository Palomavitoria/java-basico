# Exercício 05 – Relógio com Java Swing ⏰

## 📝 Descrição

Neste exercício, foi desenvolvida uma interface gráfica utilizando a biblioteca **Java Swing**, com o objetivo de exibir a data e a hora atuais do sistema.

A aplicação possui uma imagem de calendário, um texto informativo e um botão. Ao clicar no botão, a data e a hora atuais são exibidas na tela.

## 🛠️ Conceitos utilizados

- Biblioteca Swing.
- JFrame e JLabel.
- JButton.
- Classe Date.
- Eventos de clique (`ActionListener`).
- Manipulação de componentes gráficos.

## 💻 Código-fonte

```java
package cursoemvideo;

import java.util.Date;

public class TelaRelogio extends javax.swing.JFrame {

    private static final java.util.logging.Logger logger =
            java.util.logging.Logger.getLogger(TelaRelogio.class.getName());

    public TelaRelogio() {
        initComponents();
    }

    @SuppressWarnings("unchecked")
    private void initComponents() {

        jLabel1 = new javax.swing.JLabel();
        jLabel2 = new javax.swing.JLabel();
        lblHora = new javax.swing.JLabel();
        btnHora = new javax.swing.JButton();

        setDefaultCloseOperation(javax.swing.WindowConstants.EXIT_ON_CLOSE);

        jLabel1.setIcon(new javax.swing.ImageIcon(
                getClass().getResource("/imagens/calendario.png")));

        jLabel2.setText("Data e Hora Atuais");

        lblHora.setFont(new java.awt.Font("Segoe UI", 0, 18));
        lblHora.setForeground(new java.awt.Color(102, 102, 102));
        lblHora.setText("Clique no Botão");

        btnHora.setText("Clique Aqui");
        btnHora.addActionListener(this::btnHoraActionPerformed);

        javax.swing.GroupLayout layout =
                new javax.swing.GroupLayout(getContentPane());

        getContentPane().setLayout(layout);

        layout.setHorizontalGroup(
            layout.createParallelGroup(
                    javax.swing.GroupLayout.Alignment.LEADING)
                .addGroup(layout.createSequentialGroup()
                    .addGap(27, 27, 27)
                    .addComponent(jLabel1)
                    .addPreferredGap(
                            javax.swing.LayoutStyle.ComponentPlacement.RELATED)
                    .addGroup(layout.createParallelGroup(
                            javax.swing.GroupLayout.Alignment.LEADING)
                        .addComponent(jLabel2,
                                javax.swing.GroupLayout.PREFERRED_SIZE,
                                534,
                                javax.swing.GroupLayout.PREFERRED_SIZE)
                        .addComponent(btnHora,
                                javax.swing.GroupLayout.PREFERRED_SIZE,
                                441,
                                javax.swing.GroupLayout.PREFERRED_SIZE)
                        .addComponent(lblHora,
                                javax.swing.GroupLayout.PREFERRED_SIZE,
                                932,
                                javax.swing.GroupLayout.PREFERRED_SIZE))
                    .addContainerGap(
                            javax.swing.GroupLayout.DEFAULT_SIZE,
                            Short.MAX_VALUE))
        );

        layout.setVerticalGroup(
            layout.createParallelGroup(
                    javax.swing.GroupLayout.Alignment.LEADING)
                .addGroup(layout.createSequentialGroup()
                    .addGroup(layout.createParallelGroup(
                            javax.swing.GroupLayout.Alignment.LEADING)
                        .addGroup(layout.createSequentialGroup()
                            .addContainerGap()
                            .addComponent(jLabel1,
                                    javax.swing.GroupLayout.PREFERRED_SIZE,
                                    213,
                                    javax.swing.GroupLayout.PREFERRED_SIZE))
                        .addGroup(layout.createSequentialGroup()
                            .addGap(79, 79, 79)
                            .addComponent(jLabel2)
                            .addPreferredGap(
                                    javax.swing.LayoutStyle.ComponentPlacement.RELATED)
                            .addComponent(lblHora,
                                    javax.swing.GroupLayout.PREFERRED_SIZE,
                                    16,
                                    javax.swing.GroupLayout.PREFERRED_SIZE)
                            .addPreferredGap(
                                    javax.swing.LayoutStyle.ComponentPlacement.UNRELATED)
                            .addComponent(btnHora)))
                    .addContainerGap(1101, Short.MAX_VALUE))
        );

        pack();
    }

    private void btnHoraActionPerformed(java.awt.event.ActionEvent evt) {

        Date relogio = new Date();
        lblHora.setText(relogio.toString());
    }

    public static void main(String args[]) {

        try {
            for (javax.swing.UIManager.LookAndFeelInfo info :
                    javax.swing.UIManager.getInstalledLookAndFeels()) {

                if ("Nimbus".equals(info.getName())) {
                    javax.swing.UIManager.setLookAndFeel(info.getClassName());
                    break;
                }
            }

        } catch (ReflectiveOperationException |
                 javax.swing.UnsupportedLookAndFeelException ex) {

            logger.log(java.util.logging.Level.SEVERE, null, ex);
        }

        java.awt.EventQueue.invokeLater(
                () -> new TelaRelogio().setVisible(true));
    }

    private javax.swing.JButton btnHora;
    private javax.swing.JLabel jLabel1;
    private javax.swing.JLabel jLabel2;
    private javax.swing.JLabel lblHora;
}
```

## 🖼️ Resultado

A aplicação apresenta a data e a hora atuais após o clique no botão.

<img width="967" height="322" alt="Captura de tela 2026-12-27 192258" src="https://github.com/user-attachments/assets/28941804-d996-467f-aaf4-11ab93ed47e9" />


<img width="832" height="297" alt="Captura de tela 2026-12-27 192309" src="https://github.com/user-attachments/assets/7776d812-8d69-40c8-990a-fe967caaa082" />



---

**Curso:** Java Básico – Curso em Vídeo  
**Professor:** Gustavo Guanabara
